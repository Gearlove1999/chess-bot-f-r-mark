#hier kommt der code rein weil ich kb habe alles herauszufinden
#KOPIER ES EINFACH
import threading
import tkinter as tk
from tkinter import ttk
from selenium import webdriver
from selenium.webdriver.chrome.options import Options
from selenium.webdriver.common.by import By
from bs4 import BeautifulSoup
import re
import time
import chess
from stockfish import Stockfish
import sys
import json  # Wichtig für json.dumps bei den Pfeilen

# ---------------- KONFIGURATION & GLOBALS ----------------

STOCKFISH_PATH = "/usr/games/stockfish"  # Pfad ggf. anpassen (Windows: C:/.../stockfish.exe)

# Globale Konfigurations-Variablen (werden von GUI gesteuert)
bot_config = {
    "active": False,          # Standardmäßig aus
    "depth": 15,              # Standard Tiefe
    "time": 500,              # Standard Zeit in ms
    "style": "Standard"       # Pfeil-Stil
}

# Globale Referenz für den Treiber und Stockfish
driver = None
stockfish = None

# ---------------- STOCKFISH ----------------

def initialize_stockfish():
    global stockfish
    try:
        stockfish = Stockfish(STOCKFISH_PATH, parameters={
            "Threads": 2,
            "Minimum Thinking Time": bot_config["time"],
            "MultiPV": 3,
            "Hash": 16,
            "Skill Level": 20
        })
        # Initiale Tiefe setzen
        stockfish.set_depth(bot_config["depth"])
        print("Stockfish erfolgreich geladen.")
    except Exception as e:
        print(f"Stockfish Fehler (Pfad prüfen!): {e}")
        stockfish = None

def get_top_moves(fen):
    global stockfish
    if stockfish is None:
        return []

    # Update Parameter live aus der GUI Konfiguration
    try:
        stockfish.update_engine_parameters({
            "Minimum Thinking Time": int(bot_config["time"]),
            "MultiPV": 3
        })
        stockfish.set_depth(int(bot_config["depth"]))
    except:
        pass

    stockfish.set_fen_position(fen)
    return stockfish.get_top_moves(3)

# ---------------- FEN EXTRACTION (Chess.com) ----------------

def extract_fen_from_chesscom(driver):
    try:
        board_element = driver.find_element(By.CSS_SELECTOR, "wc-chess-board")
    except:
        return None
        
    html = board_element.get_attribute("innerHTML")

    piece_map = {
        'br': 'r', 'bn': 'n', 'bb': 'b', 'bq': 'q', 'bk': 'k', 'bp': 'p',
        'wr': 'R', 'wn': 'N', 'wb': 'B', 'wq': 'Q', 'wk': 'K', 'wp': 'P'
    }

    board = [['.'] * 8 for _ in range(8)]
    pieces = re.findall(r'piece(?: (\w+))? square-(\d+)(?: (\w+))?', html)

    for match in pieces:
        piece_class = None
        square = None
        for m in match:
            if m and m.isdigit():
                square = m
            elif m in piece_map:
                piece_class = m

        if square:
            file = int(square[0]) - 1
            rank = 8 - int(square[1])
            board[rank][file] = piece_map.get(piece_class, '.')

    fen = ""
    for row in board:
        empty = 0
        for p in row:
            if p == '.':
                empty += 1
            else:
                if empty:
                    fen += str(empty)
                    empty = 0
                fen += p
        if empty:
            fen += str(empty)
        fen += "/"

    return fen[:-1]

def extract_game_info(driver):
    try:
        # Optimierung: Nicht bei jedem Loop soup parsen, wenn board Element reicht
        board_element = driver.find_element(By.CSS_SELECTOR, "wc-chess-board")
        board_classes = board_element.get_attribute("class")
    except:
        return None, 'w', None

    my_side = 'b' if 'flipped' in board_classes else 'w'

    fen_part = extract_fen_from_chesscom(driver)
    if not fen_part:
        return None, my_side, None

    # Side to move Logik via DOM
    try:
        soup = BeautifulSoup(driver.page_source, "html.parser")
        move_list = soup.find("wc-simple-move-list")
        
        if move_list:
            moves = move_list.find_all(class_="main-line-ply")
            side_to_move = 'w' if len(moves) % 2 == 0 else 'b'
        else:
            side_to_move = 'w'
    except:
        side_to_move = 'w'

    full_fen = f"{fen_part} {side_to_move} - - 0 1"
    return full_fen, my_side, side_to_move

# ---------------- ARROW DRAWING (Erweitert) ----------------

def clear_arrows(driver):
    js = """
    let board = document.querySelector('wc-chess-board');
    if (board) {
        let old = board.querySelector('#bot-arrows-layer');
        if (old) old.remove();
    }
    """
    try:
        driver.execute_script(js)
    except:
        pass

def draw_arrows(driver, moves_data, my_side):
    # Farben: 1. Grün (#32CD32), 2. Orange (#FF8C00), 3. Rot (#FF0000)
    colors = ["#32CD32", "#FF8C00", "#FF0000"] 
    
    style_choice = bot_config["style"]
    
    # CSS Eigenschaften basierend auf Style
    stroke_width = "1.8"
    dash_array = "none"
    opacity = "0.8"
    filter_effect = "none" # Standard kein Filter

    if style_choice == "Dick":
        stroke_width = "3.5"
    elif style_choice == "Gepunktet":
        dash_array = "4, 3"
    elif style_choice == "Neon":
        stroke_width = "2.0"
        opacity = "1.0"
        
    arrows_js_data = []

    # Umkehren damit bester Move (Index 0) als letztes gezeichnet wird (ganz oben)
    moves_to_draw = moves_data[:3]
    moves_to_draw.reverse() 
    total_moves = len(moves_to_draw)

    for i, move_info in enumerate(moves_to_draw):
        move_str = move_info['Move']
        
        # Rang wiederherstellen: 0 = Best, 1 = 2nd, 2 = 3rd
        original_rank = (total_moves - 1) - i
        color = colors[original_rank] if original_rank < len(colors) else "#999999"
        
        from_sq = move_str[:2]
        to_sq = move_str[2:4]

        def get_coords(sq, is_flipped):
            file = ord(sq[0]) - ord('a')
            rank = int(sq[1]) - 1
            if is_flipped:
                file = 7 - file
                rank = 7 - rank
            x = file * 12.5 + 6.25
            y = (7 - rank) * 12.5 + 6.25
            return x, y

        flipped = (my_side == 'b')
        fx, fy = get_coords(from_sq, flipped)
        tx, ty = get_coords(to_sq, flipped)
        
        arrows_js_data.append({
            'fx': fx, 'fy': fy, 'tx': tx, 'ty': ty, 
            'color': color, 'id': original_rank
        })

    data_json = json.dumps(arrows_js_data)

    # Neon Filter Definition (nur wenn benötigt)
    filter_def = ""
    if style_choice == "Neon":
        filter_def = """
        <filter id="neon-glow" x="-50%" y="-50%" width="200%" height="200%">
            <feGaussianBlur stdDeviation="1.5" result="coloredBlur"/>
            <feMerge>
                <feMergeNode in="coloredBlur"/>
                <feMergeNode in="SourceGraphic"/>
            </feMerge>
        </filter>
        """
        # Hinweis: filter_effect Variable wird hier nicht direkt im JS-String genutzt, 
        # sondern wir setzen das Attribut unten bedingt.

    js = f"""
    let board = document.querySelector('wc-chess-board');
    if (!board) return;

    let old = board.querySelector('#bot-arrows-layer');
    if (old) old.remove();

    let svg = document.createElementNS("http://www.w3.org/2000/svg", "svg");
    svg.setAttribute("id", "bot-arrows-layer");
    svg.setAttribute("viewBox", "0 0 100 100");
    svg.style.position = "absolute";
    svg.style.top = "0";
    svg.style.left = "0";
    svg.style.width = "100%";
    svg.style.height = "100%";
    svg.style.pointerEvents = "none";
    svg.style.zIndex = "100";

    svg.innerHTML = `{filter_def}`; 

    let defs = document.createElementNS("http://www.w3.org/2000/svg", "defs");
    svg.appendChild(defs);

    let arrows = {data_json};

    arrows.forEach(arrow => {{
        let markerId = 'arrowhead-' + arrow.id;
        let marker = document.createElementNS("http://www.w3.org/2000/svg", "marker");
        marker.setAttribute("id", markerId);
        marker.setAttribute("markerWidth", "4");
        marker.setAttribute("markerHeight", "4");
        marker.setAttribute("refX", "2"); 
        marker.setAttribute("refY", "2");
        marker.setAttribute("orient", "auto");

        let mPath = document.createElementNS("http://www.w3.org/2000/svg", "path");
        mPath.setAttribute("d", "M0,0 L4,2 L0,4 Z");
        mPath.setAttribute("fill", arrow.color);
        mPath.style.opacity = "{opacity}";
        
        marker.appendChild(mPath);
        defs.appendChild(marker);

        let line = document.createElementNS("http://www.w3.org/2000/svg", "line");
        line.setAttribute("x1", arrow.fx);
        line.setAttribute("y1", arrow.fy);
        line.setAttribute("x2", arrow.tx);
        line.setAttribute("y2", arrow.ty);
        line.setAttribute("stroke", arrow.color);
        line.setAttribute("stroke-width", "{stroke_width}");
        line.setAttribute("stroke-linecap", "round");
        line.setAttribute("stroke-dasharray", "{dash_array}");
        line.setAttribute("marker-end", "url(#" + markerId + ")");
        line.style.opacity = "{opacity}";
        
        if ("{style_choice}" === "Neon") {{
            line.setAttribute("filter", "drop-shadow(0 0 1px " + arrow.color + ")");
        }}

        svg.appendChild(line);
    }});

    board.appendChild(svg);
    """
    driver.execute_script(js)

# ---------------- BOT LOOP (THREAD) ----------------

def bot_loop():
    global driver
    
    # Chrome Setup
    options = Options()
    options.add_experimental_option("debuggerAddress", "127.0.0.1:9222")
    
    try:
        driver = webdriver.Chrome(options=options)
        print("Verbunden mit Chrome.")
    except Exception as e:
        print("FEHLER: Chrome Debugging Port 9222 nicht gefunden.")
        print("Starte Chrome mit: google-chrome --remote-debugging-port=9222")
        return

    initialize_stockfish()
    last_fen = None

    while True:
        # Wenn Bot aus ist, nichts tun, nur warten
        if not bot_config["active"]:
            if last_fen != "inactive":
                clear_arrows(driver)
                last_fen = "inactive"
            time.sleep(0.5)
            continue

        try:
            fen, my_side, side_to_move = extract_game_info(driver)
        except:
            time.sleep(1)
            continue

        if not fen:
            time.sleep(1)
            continue

        # Wenn Gegner am Zug
        if side_to_move != my_side:
            if last_fen != "cleared":
                clear_arrows(driver)
                last_fen = "cleared"
            time.sleep(0.1)
            continue
        
        # Ich bin am Zug
        if fen != last_fen:
            last_fen = fen
            
            board = chess.Board(fen)
            if board.is_game_over():
                clear_arrows(driver)
                last_fen = None
                time.sleep(3)
                continue

            # Berechnung
            top_moves = get_top_moves(board.fen())
            
            if top_moves and bot_config["active"]:
                draw_arrows(driver, top_moves, my_side)

        time.sleep(0.1)

# ---------------- GUI ----------------

def start_gui():
    root = tk.Tk()
    root.title("Chess Bot Controller")
    root.geometry("350x400")
    root.resizable(False, False)
    root.configure(bg="#2b2b2b")

    style = ttk.Style()
    style.theme_use('clam')
    
    # Styles definieren
    style.configure("TLabel", background="#2b2b2b", foreground="white", font=("Arial", 10))
    style.configure("TButton", font=("Arial", 10, "bold"), padding=5)
    style.configure("Header.TLabel", font=("Arial", 14, "bold"), foreground="#4caf50")
    
    # --- UI Elements ---
    
    # Header
    lbl_title = ttk.Label(root, text="Bot Steuerung", style="Header.TLabel")
    lbl_title.pack(pady=15)

    # ON/OFF Button Logic
    def toggle_bot():
        bot_config["active"] = not bot_config["active"]
        if bot_config["active"]:
            btn_toggle.configure(text="BOT IST AN", style="On.TButton")
        else:
            btn_toggle.configure(text="BOT IST AUS", style="Off.TButton")
            # Pfeile löschen wenn ausgeschaltet wird
            if driver:
                clear_arrows(driver)

    style.configure("Off.TButton", background="#f44336", foreground="white") # Rot
    style.configure("On.TButton", background="#4caf50", foreground="white")  # Grün

    btn_toggle = ttk.Button(root, text="BOT IST AUS", command=toggle_bot, style="Off.TButton")
    btn_toggle.pack(pady=10, fill="x", padx=40)

    ttk.Separator(root, orient='horizontal').pack(fill='x', pady=10, padx=20)

    # Settings Frame
    frm_settings = tk.Frame(root, bg="#2b2b2b")
    frm_settings.pack(pady=5)

    # --- KORRIGIERTE REIHENFOLGE HIER ---

    # Depth
    ttk.Label(frm_settings, text="Stockfish Tiefe (Depth):").grid(row=0, column=0, sticky="w", pady=5)
    
    # 1. Erst Label erstellen
    lbl_depth_val = ttk.Label(frm_settings, text=str(bot_config["depth"]))
    lbl_depth_val.grid(row=1, column=1)

    # 2. Dann Funktion definieren
    def update_depth(val):
        bot_config["depth"] = int(float(val))
        lbl_depth_val.config(text=str(bot_config["depth"]))
    
    # 3. Zuletzt Slider erstellen
    scale_depth = ttk.Scale(frm_settings, from_=1, to=25, orient="horizontal", command=update_depth)
    scale_depth.set(bot_config["depth"])
    scale_depth.grid(row=1, column=0, sticky="we", padx=5)

    # Time
    ttk.Label(frm_settings, text="Denkzeit (Min ms):").grid(row=2, column=0, sticky="w", pady=(15, 5))
    
    # 1. Erst Label erstellen
    lbl_time_val = ttk.Label(frm_settings, text=f"{bot_config['time']} ms")
    lbl_time_val.grid(row=3, column=1)

    # 2. Dann Funktion definieren
    def update_time(val):
        bot_config["time"] = int(float(val))
        lbl_time_val.config(text=f"{bot_config['time']} ms")

    # 3. Zuletzt Slider erstellen
    scale_time = ttk.Scale(frm_settings, from_=10, to=2000, orient="horizontal", command=update_time)
    scale_time.set(bot_config["time"])
    scale_time.grid(row=3, column=0, sticky="we", padx=5)

    # Arrow Style
    ttk.Label(frm_settings, text="Pfeil Design:").grid(row=4, column=0, sticky="w", pady=(15, 5))
    
    def change_style(event):
        bot_config["style"] = cb_style.get()

    styles = ["Standard", "Neon", "Gepunktet", "Dick"]
    cb_style = ttk.Combobox(frm_settings, values=styles, state="readonly")
    cb_style.current(0)
    cb_style.bind("<<ComboboxSelected>>", change_style)
    cb_style.grid(row=5, column=0, columnspan=2, sticky="we", padx=5)

    # Status Footer
    lbl_status = ttk.Label(root, text="Bot bereit. Drücke Start.", font=("Arial", 8))
    lbl_status.pack(side="bottom", pady=10)

    root.mainloop()

# ---------------- MAIN START ----------------

if __name__ == "__main__":
    # Bot Logic in einem separaten Thread starten, damit GUI nicht einfriert
    bot_thread = threading.Thread(target=bot_loop, daemon=True)
    bot_thread.start()
    
    # GUI im Main Thread starten
    start_gui()
