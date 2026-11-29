#!/usr/bin/env python3
# -*- coding: utf-8 -*-
# ==============================================================================
#  GuideOS Bildschirmfoto-Editor – GTK4 + libadwaita
#  Version:   3.2-0-combined
#  Stand:     2026-11-28
#  Autor:     evilware666 & Helga (KI Assisitent)
#  Lizenz:    GPLv.3
# ==============================================================================

import sys
import os
import io
import re
import math
import json
import time
import uuid
import shutil
import subprocess
import tempfile
import warnings
from datetime import datetime

warnings.filterwarnings("ignore", category=DeprecationWarning)

import cairo
import gi
gi.require_version("Gtk", "4.0")
gi.require_version("Adw", "1")
from gi.repository import Gtk, Adw, Gdk, GdkPixbuf, GLib, Gio

# ==============================================================================
#  KONSTANTEN & STANDARD-EINSTELLUNGEN
# ==============================================================================

APP_ID = "de.guideos.ScreenshotEditor"
CONFIG_FILE = os.path.expanduser("~/.config/guideos-screenshot-editor.json")
PIXMAPS_DIR = "/usr/share/pixmaps/"

X11_BLUE_RGB = (0.1451, 0.4510, 0.7490)
OVERLAY_ALPHA = 0.28

# Kleine Korrektur (~2 mm links / ~3–4 mm unten bei Standard-DPI) für X11-Bereichsauswahl
X11_AREA_X_OFFSET_PX = 1
X11_AREA_Y_OFFSET_PX = 22

LINE_WIDTH_TOOLS = (
    "line",
    "rect",
    "ellipse",
    "arrow",
    "marker",
    "freehand",
)

DEFAULT_TOOL_SETTINGS = {
    "color": [0.1451, 0.4510, 0.7490, 1.0],
    "line_width": 3.0,
    "tool_line_widths": {t: 3.0 for t in LINE_WIDTH_TOOLS},
    "text_size": 24.0,
    "magnifier_scale": 2.0,
    "pixel_size": 10,
    "zoom_level": 0.4,
}

DEFAULT_WINDOW_STATES = {
    "start": {"width": 380, "height": 240, "maximized": False},
    "editor": {"width": 1100, "height": 800, "maximized": False},
}

# ==============================================================================
#  HILFSFUNKTIONEN (CSS, SESSION)
# ==============================================================================

def _apply_css(css_text, priority=Gtk.STYLE_PROVIDER_PRIORITY_APPLICATION):
    display = Gdk.Display.get_default()
    if display is None:
        return
    provider = Gtk.CssProvider()
    if hasattr(provider, "load_from_string"):
        provider.load_from_string(css_text)
    else:
        provider.load_from_data(css_text.encode("utf-8"))
    Gtk.StyleContext.add_provider_for_display(display, provider, priority)


def is_wayland_session():
    session_type = os.environ.get("XDG_SESSION_TYPE", "").lower()
    if session_type == "wayland":
        return True
    if os.environ.get("WAYLAND_DISPLAY"):
        display = Gdk.Display.get_default()
        if display and "Wayland" in type(display).__name__:
            return True
    return False

# ==============================================================================
#  KONFIGURATION & PERSISTENZ
# ==============================================================================

def _load_config():
    try:
        if os.path.exists(CONFIG_FILE):
            with open(CONFIG_FILE, "r") as f:
                return json.load(f)
    except Exception:
        pass
    return {}


def _save_config(updates):
    try:
        os.makedirs(os.path.dirname(CONFIG_FILE), exist_ok=True)
        cfg = _load_config()
        cfg.update(updates)
        with open(CONFIG_FILE, "w") as f:
            json.dump(cfg, f, indent=2)
    except Exception as e:
        print(f"Konnte Config nicht speichern: {e}")


def load_window_state(key):
    defaults = DEFAULT_WINDOW_STATES.get(
        key, {"width": 800, "height": 600, "maximized": False}
    )
    cfg = _load_config()
    win_cfg = cfg.get("window_states", {})
    if not isinstance(win_cfg, dict):
        return dict(defaults)
    entry = win_cfg.get(key, {})
    if not isinstance(entry, dict):
        return dict(defaults)
    try:
        w = int(entry.get("width", defaults["width"]))
        h = int(entry.get("height", defaults["height"]))
        m = bool(entry.get("maximized", defaults["maximized"]))
        return {
            "width": max(300, w),
            "height": max(300, h),
            "maximized": m,
        }
    except Exception:
        return dict(defaults)


def save_window_state(key, width, height, maximized):
    cfg = _load_config()
    win_states = cfg.get("window_states")
    if not isinstance(win_states, dict):
        win_states = {}
    win_states[key] = {
        "width": max(300, int(width)),
        "height": max(300, int(height)),
        "maximized": bool(maximized),
    }
    _save_config({"window_states": win_states})


def _attach_window_state_persistence(win, state_key):
    state = load_window_state(state_key)
    win.set_default_size(state["width"], state["height"])
    if state["maximized"]:
        win.maximize()

    def _capture_current_state():
        w = win.get_width()
        h = win.get_height()
        if w <= 0 or h <= 0:
            w, h = win.get_default_size()
        is_max = bool(win.is_maximized())
        if not is_max and w > 0 and h > 0:
            save_window_state(state_key, w, h, False)
        elif is_max:
            prev = load_window_state(state_key)
            save_window_state(state_key, prev["width"], prev["height"], True)

    def _on_notify_max(_w, _pspec):
        _capture_current_state()

    def _on_close_request(_w, *_args):
        _capture_current_state()
        return False

    win.connect("notify::maximized", _on_notify_max)
    win.connect("close-request", _on_close_request)


def load_tool_settings():
    cfg = _load_config()
    out = dict(DEFAULT_TOOL_SETTINGS)
    out["tool_line_widths"] = dict(DEFAULT_TOOL_SETTINGS["tool_line_widths"])
    try:
        if isinstance(cfg.get("tool_color"), list) and len(cfg["tool_color"]) == 4:
            out["color"] = [float(x) for x in cfg["tool_color"]]
        for k_src, k_dst, cast in [
            ("tool_line_width",      "line_width",      float),
            ("tool_text_size",       "text_size",       float),
            ("tool_magnifier_scale", "magnifier_scale", float),
            ("tool_pixel_size",      "pixel_size",      int),
            ("tool_zoom_level",      "zoom_level",      float),
        ]:
            if k_src in cfg:
                out[k_dst] = cast(cfg[k_src])

        for t in LINE_WIDTH_TOOLS:
            out["tool_line_widths"][t] = out["line_width"]

        saved_widths = cfg.get("tool_line_widths")
        if isinstance(saved_widths, dict):
            for t in LINE_WIDTH_TOOLS:
                if t in saved_widths:
                    out["tool_line_widths"][t] = float(saved_widths[t])
    except Exception:
        pass
    return out


def save_tool_settings(s):
    widths_map = {}
    src_map = s.get("tool_line_widths") or {}
    for t in LINE_WIDTH_TOOLS:
        widths_map[t] = float(src_map.get(t, s["line_width"]))

    _save_config({
        "tool_color":           list(s["color"]),
        "tool_line_width":      float(s["line_width"]),
        "tool_line_widths":     widths_map,
        "tool_text_size":       float(s["text_size"]),
        "tool_magnifier_scale": float(s["magnifier_scale"]),
        "tool_pixel_size":      int(s["pixel_size"]),
        "tool_zoom_level":      float(s["zoom_level"]),
    })


def load_save_folder():
    folder = _load_config().get("save_folder")
    if folder and os.path.isdir(folder):
        return folder
    home = os.path.expanduser("~")
    for candidate in ("Bilder", "Pictures"):
        path = os.path.join(home, candidate)
        if os.path.isdir(path):
            return path
    return home


def save_save_folder(folder):
    _save_config({"save_folder": folder})


def load_timer_setting():
    d = _load_config().get("timer_delay", 0)
    return d if d in (0, 3, 5, 10) else 0


def save_timer_setting(d):
    _save_config({"timer_delay": d})


def load_default_app():
    cfg = _load_config()
    return cfg.get("default_app"), cfg.get("default_app_name")


def save_default_app(app_path, app_name):
    _save_config({"default_app": app_path, "default_app_name": app_name})

# ==============================================================================
#  ICON-LOADER & APP-ICONS
# ==============================================================================

_ICON_CACHE = {}
_ICON_DIR_LISTING = None


def _get_dir_listing():
    global _ICON_DIR_LISTING
    if _ICON_DIR_LISTING is not None:
        return _ICON_DIR_LISTING

    import unicodedata
    listing = {}
    try:
        for f in os.listdir(PIXMAPS_DIR):
            key = unicodedata.normalize("NFC", f).lower()
            listing[key] = f
            base, _ = os.path.splitext(f)
            key2 = unicodedata.normalize("NFC", base).lower()
            listing.setdefault(key2, f)
    except Exception as e:
        print(f"✘ Kann {PIXMAPS_DIR} nicht lesen: {e}", flush=True)

    _ICON_DIR_LISTING = listing
    return listing


def _find_icon_file(name):
    import unicodedata
    listing = _get_dir_listing()
    extensions = [".png", ".svg", ".jpg", ".jpeg"]
    if "." in name and name.rsplit(".", 1)[-1].lower() in (
            "png", "svg", "jpg", "jpeg"):
        candidates = [name]
    else:
        candidates = [name + ext for ext in extensions]

    for cand in candidates:
        key = unicodedata.normalize("NFC", cand).lower()
        if key in listing:
            return os.path.join(PIXMAPS_DIR, listing[key])
    return None


def load_pixmap_icon(custom_names, size):
    for name in custom_names:
        path = _find_icon_file(name)
        if not path:
            continue
        key = (path, size)
        if key in _ICON_CACHE:
            texture = _ICON_CACHE[key]
            img = Gtk.Image.new_from_paintable(texture)
            img.set_pixel_size(size)
            return img
        try:
            gfile = Gio.File.new_for_path(path)
            texture = Gdk.Texture.new_from_file(gfile)
            _ICON_CACHE[key] = texture
            img = Gtk.Image.new_from_paintable(texture)
            img.set_pixel_size(size)
            return img
        except Exception:
            pass
        try:
            with open(path, "rb") as f:
                data = f.read()
            gbytes = GLib.Bytes.new(data)
            texture = Gdk.Texture.new_from_bytes(gbytes)
            _ICON_CACHE[key] = texture
            img = Gtk.Image.new_from_paintable(texture)
            img.set_pixel_size(size)
            return img
        except Exception:
            pass
        try:
            pb = GdkPixbuf.Pixbuf.new_from_file(path)
            texture = Gdk.Texture.new_from_pixbuf(pb)
            _ICON_CACHE[key] = texture
            img = Gtk.Image.new_from_paintable(texture)
            img.set_pixel_size(size)
            return img
        except Exception:
            pass
    return None


def load_program_icon():
    for name in ("guideos-screenshot.png", "guideos.png",
                 "screenshot-editor.png", "Bildschirmfoto.png"):
        path = os.path.join(PIXMAPS_DIR, name)
        if os.path.exists(path):
            return path
    return None


def get_app_icon(app_name, app_path):
    display = Gdk.Display.get_default()
    if display is None:
        return None
    theme = Gtk.IconTheme.get_for_display(display)

    icon_map = {"gimp": "gimp", "krita": "krita", "pinta": "pinta",
                "inkscape": "inkscape", "eog": "eog", "shotwell": "shotwell",
                "libreoffice": "libreoffice-draw",
                "kolourpaint": "kolourpaint", "mypaint": "mypaint",
                "firefox": "firefox", "google-chrome": "google-chrome",
                "chromium": "chromium-browser", "display": "imagemagick"}

    names = [app_name.lower(),
             app_path.split("/")[-1].lower(),
             app_name.lower().replace(" ", ""),
             app_name.lower().replace(" ", "-")]
    candidates = []
    for n in names:
        if n in icon_map:
            candidates.append(icon_map[n])
        candidates.append(n)
    candidates.extend(["applications-graphics", "image-x-generic", "image-viewer"])

    for ic in candidates:
        try:
            if theme.has_icon(ic):
                return theme.load_icon(ic, 32, 0)
        except Exception:
            pass

    for p in (f"/usr/share/applications/{app_name.lower()}.desktop",
              f"/usr/share/applications/{app_path.split('/')[-1]}.desktop"):
        if os.path.exists(p):
            try:
                with open(p, "r", errors="ignore") as f:
                    for line in f:
                        if line.startswith("Icon="):
                            ic = line.split("=", 1)[1].strip()
                            try:
                                if theme.has_icon(ic):
                                    return theme.load_icon(ic, 32, 0)
                            except Exception:
                                pass
            except Exception:
                pass
    return None


def find_installed_image_apps():
    known = [("GIMP", "gimp"), ("Krita", "krita"), ("Pinta", "pinta"),
             ("Inkscape", "inkscape"), ("Shotwell", "shotwell"),
             ("GNOME Bildbetrachter", "eog"),
             ("LibreOffice Draw", "libreoffice"),
             ("KolourPaint", "kolourpaint"), ("MyPaint", "mypaint"),
             ("Firefox", "firefox"), ("Chrome", "google-chrome"),
             ("Chromium", "chromium"), ("ImageMagick", "display")]
    found = []
    paths = os.environ.get("PATH", "").split(":")
    for name, binary in known:
        for p in paths:
            full = os.path.join(p, binary)
            if os.path.exists(full) and os.access(full, os.X_OK):
                try:
                    icon = get_app_icon(name, full)
                except Exception:
                    icon = None
                found.append((name, full, icon))
                break
    return found

# ==============================================================================
#  TOOL-KONSTANTEN
# ==============================================================================

class Tool:
    SELECT    = "select"
    LINE      = "line"
    RECT      = "rect"
    ELLIPSE   = "ellipse"
    ARROW     = "arrow"
    TEXT      = "text"
    MAGNIFIER = "magnifier"
    MARKER    = "marker"
    FREEHAND  = "freehand"
    PIXELATE  = "pixelate"

# ==============================================================================
#  SCREENSHOT-ENGINE (Wayland D-Bus/Portal + X11)
# ==============================================================================

class ScreenshotEngine:
    @staticmethod
    def _has(cmd):
        return shutil.which(cmd) is not None

    @staticmethod
    def _gnome_shell_dbus_capture(flash=False, include_cursor=False):
        fd, tmp_path = tempfile.mkstemp(suffix=".png", prefix="gs_dbus_")
        os.close(fd)
        try:
            cmd = [
                "gdbus", "call", "--session",
                "--dest", "org.gnome.Shell.Screenshot",
                "--object-path", "/org/gnome/Shell/Screenshot",
                "--method", "org.gnome.Shell.Screenshot.Screenshot",
                "true" if include_cursor else "false",
                "true" if flash else "false",
                tmp_path,
            ]
            res = subprocess.run(cmd, capture_output=True, text=True, timeout=5)
            if res.returncode == 0 and os.path.exists(tmp_path) and os.path.getsize(tmp_path) > 0:
                return GdkPixbuf.Pixbuf.new_from_file(tmp_path)
        except Exception:
            pass
        finally:
            if os.path.exists(tmp_path):
                try:
                    os.unlink(tmp_path)
                except Exception:
                    pass
        return None

    @staticmethod
    def _gnome_shell_dbus_window_capture(flash=False, include_cursor=False, include_frame=True):
        fd, tmp_path = tempfile.mkstemp(suffix=".png", prefix="gs_dbus_win_")
        os.close(fd)
        try:
            cmd = [
                "gdbus", "call", "--session",
                "--dest", "org.gnome.Shell.Screenshot",
                "--object-path", "/org/gnome/Shell/Screenshot",
                "--method", "org.gnome.Shell.Screenshot.ScreenshotWindow",
                "true" if include_frame else "false",
                "true" if include_cursor else "false",
                "true" if flash else "false",
                tmp_path,
            ]
            res = subprocess.run(cmd, capture_output=True, text=True, timeout=3)
            if res.returncode == 0 and os.path.exists(tmp_path) and os.path.getsize(tmp_path) > 0:
                return GdkPixbuf.Pixbuf.new_from_file(tmp_path)
        except Exception:
            pass
        finally:
            if os.path.exists(tmp_path):
                try:
                    os.unlink(tmp_path)
                except Exception:
                    pass
        return None

    @staticmethod
    def _xdg_portal_capture(interactive=False):
        try:
            bus = Gio.bus_get_sync(Gio.BusType.SESSION, None)
            token = f"guideos_{uuid.uuid4().hex[:8]}"
            sender = bus.get_unique_name().lstrip(":").replace(".", "_")
            req_path = f"/org/freedesktop/portal/desktop/request/{sender}/{token}"
            result_holder = {"uri": None, "done": False}
            loop = GLib.MainLoop()

            def _on_response(_conn, _sender, _path, _iface, _sig, params):
                resp_code, results = params.unpack()
                if resp_code == 0 and isinstance(results, dict):
                    result_holder["uri"] = results.get("uri")
                result_holder["done"] = True
                loop.quit()

            sub_id = bus.signal_subscribe(
                "org.freedesktop.portal.Desktop",
                "org.freedesktop.portal.Request",
                "Response",
                req_path,
                None,
                Gio.DBusSignalFlags.NO_MATCH_RULE,
                _on_response,
            )

            opts = {
                "handle_token": GLib.Variant("s", token),
                "interactive": GLib.Variant("b", bool(interactive)),
            }
            bus.call_sync(
                "org.freedesktop.portal.Desktop",
                "/org/freedesktop/portal/desktop",
                "org.freedesktop.portal.Screenshot",
                "Screenshot",
                GLib.Variant("(sa{sv})", ("", opts)),
                None,
                Gio.DBusCallFlags.NONE,
                10000,
                None,
            )

            def _on_timeout():
                if not result_holder["done"]:
                    result_holder["done"] = True
                    loop.quit()
                return False

            timer_id = GLib.timeout_add(8000, _on_timeout)
            if not result_holder["done"]:
                loop.run()
            GLib.source_remove(timer_id)
            bus.signal_unsubscribe(sub_id)

            uri = result_holder["uri"]
            if uri and uri.startswith("file://"):
                path = GLib.filename_from_uri(uri)[0]
                if path and os.path.exists(path):
                    pb = GdkPixbuf.Pixbuf.new_from_file(path)
                    try:
                        os.unlink(path)
                    except Exception:
                        pass
                    return pb
        except Exception:
            pass
        return None

    @staticmethod
    def _wayland_capture():
        pb = ScreenshotEngine._gnome_shell_dbus_capture(flash=False, include_cursor=False)
        if pb is not None:
            return pb

        pb = ScreenshotEngine._xdg_portal_capture(interactive=False)
        if pb is not None:
            return pb

        fd, tmp_path = tempfile.mkstemp(suffix=".png", prefix="guideos_wayland_")
        os.close(fd)
        try:
            if ScreenshotEngine._has("grim"):
                res = subprocess.run(["grim", tmp_path], capture_output=True, text=True, timeout=2)
                if res.returncode == 0 and os.path.exists(tmp_path) and os.path.getsize(tmp_path) > 0:
                    return GdkPixbuf.Pixbuf.new_from_file(tmp_path)

            if ScreenshotEngine._has("gnome-screenshot"):
                res = subprocess.run(["gnome-screenshot", "-f", tmp_path], capture_output=True, text=True, timeout=2)
                if res.returncode == 0 and os.path.exists(tmp_path) and os.path.getsize(tmp_path) > 0:
                    return GdkPixbuf.Pixbuf.new_from_file(tmp_path)
        except subprocess.TimeoutExpired:
            print("Wayland-Screenshot-Tool Zeitüberschreitung (übersprungen)")
        except Exception as e:
            print(f"Wayland-Fallback fehlgeschlagen: {e}")
        finally:
            if os.path.exists(tmp_path):
                try:
                    os.unlink(tmp_path)
                except Exception:
                    pass
        return None

    @staticmethod
    def _crop_pixbuf(pb, x, y, w, h):
        if pb is None:
            return None
        pw, ph = pb.get_width(), pb.get_height()
        if pw <= 0 or ph <= 0:
            return None
        sx = max(0, min(int(x), pw - 1))
        sy = max(0, min(int(y), ph - 1))
        sw = max(1, min(int(w), pw - sx))
        sh = max(1, min(int(h), ph - sy))
        try:
            return pb.new_subpixbuf(sx, sy, sw, sh)
        except Exception:
            return pb

    @staticmethod
    def _crop_pixbuf_normalized(pb, x, y, w, h, logical_w=None, logical_h=None):
        if pb is None:
            return None
        pw, ph = pb.get_width(), pb.get_height()
        if pw <= 0 or ph <= 0:
            return None

        if logical_w and logical_h and logical_w > 0 and logical_h > 0:
            sx_ratio = pw / float(logical_w)
            sy_ratio = ph / float(logical_h)
            x_end = x + w
            y_end = y + h
            px = int(round(x * sx_ratio))
            py = int(round(y * sy_ratio))
            pww = int(round(x_end * sx_ratio)) - px
            phh = int(round(y_end * sy_ratio)) - py
        else:
            px = int(round(x))
            py = int(round(y))
            pww = int(round(w))
            phh = int(round(h))

        cx = max(0, min(px, pw - 1))
        cy = max(0, min(py, ph - 1))
        cw = max(1, min(pww, pw - cx))
        ch = max(1, min(phh, ph - cy))
        try:
            return pb.new_subpixbuf(cx, cy, cw, ch)
        except Exception:
            return pb

    @staticmethod
    def _get_active_x11_window_geometry():
        """Ermittelt (x, y, w, h) des aktiven Fensters unter X11 INKLUSIVE Dekoration."""
        if not ScreenshotEngine._has("xdotool") or not ScreenshotEngine._has("xwininfo"):
            return None

        try:
            r = subprocess.run(
                ["xdotool", "getactivewindow"],
                capture_output=True, text=True, timeout=2
            )
            if r.returncode != 0 or not r.stdout.strip():
                return None
            win_id = r.stdout.strip()

            r_info = subprocess.run(
                ["xwininfo", "-id", win_id, "-frame"],
                capture_output=True, text=True, timeout=2
            )

            if r_info.returncode == 0:
                info = r_info.stdout
                match_x = re.search(r"Absolute upper-left X:\s+(-?\d+)", info)
                match_y = re.search(r"Absolute upper-left Y:\s+(-?\d+)", info)
                match_w = re.search(r"Width:\s+(\d+)", info)
                match_h = re.search(r"Height:\s+(\d+)", info)

                if match_x and match_y and match_w and match_h:
                    return (
                        int(match_x.group(1)),
                        int(match_y.group(1)),
                        int(match_w.group(1)),
                        int(match_h.group(1))
                    )
        except Exception as e:
            print(f"xdotool/xwininfo Fenstergeometrie fehlgeschlagen: {e}")

        return None

    @staticmethod
    def capture_fullscreen():
        if is_wayland_session():
            pb = ScreenshotEngine._wayland_capture()
            if pb is not None:
                print(f"✔ Aufnahme (Wayland Vollbild): {pb.get_width()}x{pb.get_height()}")
                return pb

        if not ScreenshotEngine._has("import"):
            print("✘ ImageMagick 'import' nicht gefunden")
            return None
        fd, tmp = tempfile.mkstemp(suffix=".png", prefix="gs_full_")
        os.close(fd)
        try:
            t0 = time.time()
            r = subprocess.run(["import", "-window", "root", tmp],
                               capture_output=True, timeout=15,
                               stdin=subprocess.DEVNULL)
            t1 = time.time()
            print(f"  import dauerte {t1 - t0:.2f}s")
            if r.returncode != 0 or not os.path.exists(tmp):
                print("✘ import fehlgeschlagen")
                return None
            pb = GdkPixbuf.Pixbuf.new_from_file(tmp)
            print(f"✔ Aufnahme (Vollbild): {pb.get_width()}x{pb.get_height()}")
            return pb
        finally:
            try: os.unlink(tmp)
            except: pass

    @staticmethod
    def capture_area(x, y, w, h):
        if w < 1 or h < 1:
            return None

        if is_wayland_session():
            full_pb = ScreenshotEngine._wayland_capture()
            cropped = ScreenshotEngine._crop_pixbuf(full_pb, x, y, w, h)
            if cropped is not None:
                print(f"✔ Aufnahme (Wayland Bereich): {cropped.get_width()}x{cropped.get_height()}")
                return cropped

        if not ScreenshotEngine._has("import"):
            print("✘ ImageMagick 'import' nicht gefunden")
            return None
        fd, tmp = tempfile.mkstemp(suffix=".png", prefix="gs_area_")
        os.close(fd)
        try:
            cmd = ["import", "-window", "root",
                   "-crop", f"{int(w)}x{int(h)}+{int(x)}+{int(y)}",
                   "+repage", tmp]
            t0 = time.time()
            r = subprocess.run(cmd, capture_output=True, timeout=15,
                               stdin=subprocess.DEVNULL)
            t1 = time.time()
            print(f"  import dauerte {t1 - t0:.2f}s")
            if r.returncode != 0 or not os.path.exists(tmp):
                print("✘ Bereichsaufnahme fehlgeschlagen")
                return None
            pb = GdkPixbuf.Pixbuf.new_from_file(tmp)
            print(f"✔ Aufnahme (Bereich): {pb.get_width()}x{pb.get_height()}")
            return pb
        finally:
            try: os.unlink(tmp)
            except: pass

    @staticmethod
    def capture_active_window():
        if is_wayland_session():
            print("✘ Aktives Fenster ist unter Wayland derzeit deaktiviert")
            return None

        # X11 Pfad: Bereich inkl. Dekoration vom Root-Fenster ausschneiden
        geom = ScreenshotEngine._get_active_x11_window_geometry()
        if geom is not None:
            x, y, w, h = geom
            pb = ScreenshotEngine.capture_area(x, y, w, h)
            if pb is not None:
                print(f"✔ Aufnahme (Aktives Fenster inkl. Dekoration): {pb.get_width()}x{pb.get_height()}")
                return pb

        # Fallback, wenn xwininfo fehlschlägt: ImageMagick direkt fragen
        print("⚠ xwininfo fehlgeschlagen, nutze ImageMagick-Fallback")
        if ScreenshotEngine._has("xdotool") and ScreenshotEngine._has("import"):
            try:
                r = subprocess.run(
                    ["xdotool", "getactivewindow"],
                    capture_output=True, text=True, timeout=3
                )
                if r.returncode == 0 and r.stdout.strip():
                    win_id = r.stdout.strip()
                    fd, tmp = tempfile.mkstemp(suffix=".png", prefix="gs_win_")
                    os.close(fd)
                    try:
                        r2 = subprocess.run(
                            ["import", "-window", win_id, tmp],
                            capture_output=True, timeout=15, stdin=subprocess.DEVNULL
                        )
                        if r2.returncode == 0 and os.path.exists(tmp) and os.path.getsize(tmp) > 0:
                            pb = GdkPixbuf.Pixbuf.new_from_file(tmp)
                            print(f"✔ Aufnahme (Fenster ID {win_id} via import): {pb.get_width()}x{pb.get_height()}")
                            return pb
                    finally:
                        try:
                            os.unlink(tmp)
                        except Exception:
                            pass
            except Exception as e:
                print(f"✘ Fehler bei Fensteraufnahme: {e}")

        return None

# ==============================================================================
#  BEREICHSAUSWAHL-OVERLAY (X11-Blau, ~28 % Deckkraft)
# ==============================================================================

class AreaSelectorWindow(Gtk.Window):
    def __init__(self, parent=None, bg_pixbuf=None, **kwargs):
        super().__init__(**kwargs)
        self.set_decorated(False)
        self.set_resizable(False)
        self.set_modal(True)
        if parent is not None:
            self.set_transient_for(parent)

        self.add_css_class("gs-overlay-window")

        self.start_x = self.start_y = 0.0
        self.cur_x = self.cur_y = 0.0
        self.selecting = False
        self.result_rect = None
        self.finished = False
        self.on_finish = None

        self.bg_surface = None
        if bg_pixbuf is not None:
            w = bg_pixbuf.get_width()
            h = bg_pixbuf.get_height()
            surf = cairo.ImageSurface(cairo.FORMAT_ARGB32, w, h)
            cr = cairo.Context(surf)
            Gdk.cairo_set_source_pixbuf(cr, bg_pixbuf, 0, 0)
            cr.paint()
            self.bg_surface = surf

        display = Gdk.Display.get_default()
        if display:
            monitors = display.get_monitors()
            if monitors.get_n_items() > 0:
                geo = monitors.get_item(0).get_geometry()
                self.set_default_size(geo.width, geo.height)

        self.area = Gtk.DrawingArea()
        self.area.set_draw_func(self._on_draw, None)
        self.area.set_hexpand(True)
        self.area.set_vexpand(True)
        self.area.add_css_class("gs-overlay-area")

        click = Gtk.GestureClick()
        click.set_button(1)
        click.connect("pressed", self._on_press)
        click.connect("released", self._on_release)
        self.area.add_controller(click)

        motion = Gtk.EventControllerMotion()
        motion.connect("motion", self._on_motion)
        self.area.add_controller(motion)

        key = Gtk.EventControllerKey()
        key.connect("key-pressed", self._on_key)
        self.add_controller(key)

        self.set_child(self.area)

        _apply_css(
            """
            window.gs-overlay-window,
            window.gs-overlay-window.background,
            .gs-overlay-window,
            .gs-overlay-area {
                background: none;
                background-color: transparent;
                box-shadow: none;
            }
            """,
            Gtk.STYLE_PROVIDER_PRIORITY_USER,
        )

        self.connect("map", self._on_map)

    def _on_map(self, _w):
        self.fullscreen()
        GLib.idle_add(lambda: (self.area.grab_focus(), False)[1])
        return False

    def _on_draw(self, area, cr, width, height, data):
        r, g, b = X11_BLUE_RGB

        if self.bg_surface is not None:
            sw = self.bg_surface.get_width()
            sh = self.bg_surface.get_height()
            sx = width / sw if sw > 0 else 1.0
            sy = height / sh if sh > 0 else 1.0
            cr.save()
            cr.scale(sx, sy)
            cr.set_source_surface(self.bg_surface, 0, 0)
            cr.paint()
            cr.restore()
        else:
            cr.save()
            cr.set_operator(cairo.OPERATOR_CLEAR)
            cr.paint()
            cr.restore()

        cr.new_path()
        cr.set_operator(cairo.OPERATOR_OVER)
        cr.set_source_rgba(r, g, b, OVERLAY_ALPHA)
        cr.rectangle(0, 0, width, height)
        cr.fill()

        if self.selecting or self.result_rect:
            if self.selecting:
                x1, y1 = self.start_x, self.start_y
                x2, y2 = self.cur_x, self.cur_y
            else:
                x1, y1, w0, h0 = self.result_rect
                x2, y2 = x1 + w0, y1 + h0

            x = min(x1, x2)
            y = min(y1, y2)
            w = abs(x2 - x1)
            h = abs(y2 - y1)

            if self.bg_surface is not None:
                sw = self.bg_surface.get_width()
                sh = self.bg_surface.get_height()
                sx = width / sw if sw > 0 else 1.0
                sy = height / sh if sh > 0 else 1.0
                cr.save()
                cr.rectangle(x, y, w, h)
                cr.clip()
                cr.scale(sx, sy)
                cr.set_source_surface(self.bg_surface, 0, 0)
                cr.paint()
                cr.restore()

            cr.new_path()
            cr.set_source_rgba(r, g, b, 0.10)
            cr.rectangle(x, y, w, h)
            cr.fill()

            cr.new_path()
            cr.set_source_rgba(0.12, 0.68, 0.96, 0.95)
            cr.set_line_width(2)
            cr.rectangle(x, y, w, h)
            cr.stroke()

            cr.new_path()
            cr.select_font_face("Sans", cairo.FONT_SLANT_NORMAL,
                                cairo.FONT_WEIGHT_BOLD)
            cr.set_font_size(14)
            text = f"{int(round(w))} × {int(round(h))}"
            ext = cr.text_extents(text)
            tx = x + 10
            ty = y + 25 if y + 35 < height else y - 10
            cr.set_source_rgba(0, 0, 0, 0.75)
            cr.rectangle(tx - 5, ty - ext.height - 5,
                         ext.width + 10, ext.height + 10)
            cr.fill()
            cr.set_source_rgba(1, 1, 1, 1)
            cr.move_to(tx, ty)
            cr.show_text(text)

        cr.new_path()
        hint = ("Bereich mit der Maus aufziehen – "
                "Auswahl wird beim Loslassen übernommen   •   ESC = abbrechen")
        cr.select_font_face("Sans", cairo.FONT_SLANT_NORMAL,
                            cairo.FONT_WEIGHT_BOLD)
        cr.set_font_size(13)
        ext = cr.text_extents(hint)
        bx = (width - ext.width) / 2 - 15
        by = height - 60
        bw = ext.width + 30
        bh = ext.height + 20
        cr.set_source_rgba(0, 0, 0, 0.85)
        cr.rectangle(bx, by, bw, bh)
        cr.fill()
        cr.set_source_rgba(0.12, 0.68, 0.96, 0.95)
        cr.set_line_width(2)
        cr.rectangle(bx, by, bw, bh)
        cr.stroke()
        cr.set_source_rgba(1, 1, 1, 1)
        cr.move_to(bx + 15, by + bh / 2 + ext.height / 2 - 2)
        cr.show_text(hint)

        cr.new_path()

    def _on_press(self, gesture, n_press, x, y):
        self.start_x = x
        self.start_y = y
        self.cur_x = x
        self.cur_y = y
        self.selecting = True
        self.result_rect = None
        self.area.queue_draw()

    def _on_motion(self, ctrl, x, y):
        if self.selecting:
            self.cur_x = x
            self.cur_y = y
            self.area.queue_draw()

    def _on_release(self, gesture, n_press, x, y):
        if not self.selecting:
            return
        self.selecting = False
        x1 = min(self.start_x, x)
        y1 = min(self.start_y, y)
        w = abs(x - self.start_x)
        h = abs(y - self.start_y)
        if w >= 1.0 and h >= 1.0:
            self.result_rect = (float(x1), float(y1), float(w), float(h))
            self.area.queue_draw()
            GLib.timeout_add(120, self._finish_now)
        else:
            self.area.queue_draw()

    def _finish_now(self):
        if not self.finished:
            self.finished = True
            self._finish()
        return False

    def _on_key(self, ctrl, keyval, keycode, state):
        keyname = Gdk.keyval_name(keyval)
        if keyname == "Escape":
            self.result_rect = None
            self.finished = True
            self._finish()
            return True
        return False

    def _finish(self):
        if self.on_finish:
            self.on_finish(self.result_rect)

# ==============================================================================
#  TEXT-EINGABE-DIALOG
# ==============================================================================

class TextInputDialog:
    @staticmethod
    def show(parent, on_ok):
        dialog = Adw.MessageDialog(
            transient_for=parent, modal=True,
            heading="Text eingeben",
            body="Der Text wird an der angeklickten Stelle eingefügt.",
        )
        entry = Gtk.Entry()
        entry.set_placeholder_text("Text hier eingeben…")
        entry.set_margin_top(8); entry.set_margin_bottom(8)
        dialog.set_extra_child(entry)

        dialog.add_response("cancel", "Abbrechen")
        dialog.add_response("ok", "OK")
        dialog.set_response_appearance("ok", Adw.ResponseAppearance.SUGGESTED)
        dialog.set_default_response("ok")
        dialog.set_close_response("cancel")

        def on_response(d, response):
            if response == "ok":
                text = entry.get_text().strip()
                if text:
                    on_ok(text)
            d.close()

        dialog.connect("response", on_response)
        dialog.present()
        GLib.idle_add(lambda: (entry.grab_focus(), False)[1])

# ==============================================================================
#  EDITOR-FENSTER (Hauptanwendung)
# ==============================================================================

class EditorWindow(Adw.ApplicationWindow):

    TOOL_BTN_SIZE  = 42
    TOOL_ICON_SIZE = 26

    def __init__(self, image_pixbuf, on_back=None, **kwargs):
        super().__init__(**kwargs)
        self.set_title("GuideOS Bildschirmfoto-Editor")
        self._on_back_callback = on_back
        self._returning_to_start = False
        _attach_window_state_persistence(self, "editor")
        self.connect("close-request", self._on_window_close_request)

        icon_path = load_program_icon()
        if icon_path:
            try:
                self.set_icon_name(icon_path)
            except Exception:
                pass

        settings = load_tool_settings()

        self.original_pixbuf    = image_pixbuf
        self.background_surface = self._pixbuf_to_surface(image_pixbuf)
        self.image_width        = self.background_surface.get_width()
        self.image_height       = self.background_surface.get_height()

        self.shapes = []
        self.undo_stack = []
        self.redo_stack = []

        self.current_tool = None
        self._syncing_tools = False
        self._syncing_dropdowns = False
        self.current_color = tuple(settings["color"])
        self.current_line_width = float(settings["line_width"])
        self.tool_line_widths = dict(settings["tool_line_widths"])
        self.current_text_size = float(settings["text_size"])
        self.magnifier_scale = float(settings["magnifier_scale"])
        self.pixel_size = int(settings["pixel_size"])

        self.drawing = False
        self.start_x = self.start_y = 0.0
        self.current_x = self.current_y = 0.0
        self.freehand_points = []

        self.selected_shape = None
        self.moving_shape = False
        self.move_last_x = self.move_last_y = 0.0

        saved_zoom = float(settings.get("zoom_level", 0.4))
        display = Gdk.Display.get_default()
        target_w, target_h = 1020, 680
        if display:
            monitors = display.get_monitors()
            if monitors.get_n_items() > 0:
                geo = monitors.get_item(0).get_geometry()
                target_w = max(400, int(geo.width * 0.85))
                target_h = max(300, int(geo.height * 0.75))

        if self.image_width > target_w or self.image_height > target_h:
            fit_zoom = min(target_w / float(self.image_width),
                           target_h / float(self.image_height))
            self.zoom_level = max(0.05, min(1.0, fit_zoom))
        elif self.image_width < 300 or self.image_height < 300:
            self.zoom_level = max(saved_zoom, 1.0)
        else:
            self.zoom_level = max(0.1, min(saved_zoom, 1.0))

        self.min_zoom = 0.05
        self.max_zoom = 10.0
        self.zoom_factor = 1.08

        self.save_folder = load_save_folder()
        self.installed_apps = None
        self.default_app_path, self.default_app_name = load_default_app()

        self.tool_buttons = {}

        def make_tool_button(tool_id, label, custom_names, fallback_icon):
            if tool_id:
                b = Gtk.ToggleButton()
                b.connect("toggled", self.on_tool_toggled, tool_id)
                self.tool_buttons[tool_id] = b
            else:
                b = Gtk.Button()

            b.set_tooltip_text(label)
            b.add_css_class("tool-button")
            b.set_size_request(self.TOOL_BTN_SIZE, self.TOOL_BTN_SIZE)

            img = load_pixmap_icon(custom_names, self.TOOL_ICON_SIZE)
            if img is None:
                img = Gtk.Image.new_from_icon_name(fallback_icon)
                img.set_pixel_size(self.TOOL_ICON_SIZE)
            b.set_child(img)
            return b

        select_btn    = make_tool_button(Tool.SELECT,    "Auswählen",
                                         ["Auswahl.png", "Auswahl"],
                                         "edit-select-all-symbolic")
        line_btn      = make_tool_button(Tool.LINE,      "Linie",
                                         ["Linie.png", "Linie"],
                                         "draw-line-symbolic")
        rect_btn      = make_tool_button(Tool.RECT,      "Rechteck",
                                         ["Quadrat.png", "Quadrat",
                                          "Rechteck.png", "Rechteck"],
                                         "checkbox-checked-symbolic")
        ellipse_btn   = make_tool_button(Tool.ELLIPSE,   "Kreis",
                                         ["Kreis.png", "Kreis"],
                                         "media-record-symbolic")
        arrow_btn     = make_tool_button(Tool.ARROW,     "Pfeil",
                                         ["Pfeil.png", "Pfeil"],
                                         "go-next-symbolic")
        text_btn      = make_tool_button(Tool.TEXT,      "Text",
                                         ["Text.png", "Text"],
                                         "font-x-generic-symbolic")
        marker_btn    = make_tool_button(Tool.MARKER,    "Marker",
                                         ["Marker.png", "Marker"],
                                         "marker-symbolic")
        freehand_btn  = make_tool_button(Tool.FREEHAND,  "Freihand",
                                         ["Freihand.png", "Freihand",
                                          "Malen.png", "Malen"],
                                         "input-tablet-symbolic")
        pixelate_btn  = make_tool_button(Tool.PIXELATE,  "Verpixeln",
                                         ["Pixel.png", "Pixel"],
                                         "image-x-generic-symbolic")
        magnifier_btn = make_tool_button(Tool.MAGNIFIER, "Lupe",
                                         ["Lupe.png", "Lupe"],
                                         "zoom-in-symbolic")

        self.color_dialog = Gtk.ColorDialog()
        self.color_dialog.set_with_alpha(True)
        color_btn = Gtk.ColorDialogButton(dialog=self.color_dialog)
        rgba = Gdk.RGBA()
        rgba.red, rgba.green, rgba.blue, rgba.alpha = self.current_color
        color_btn.set_rgba(rgba)
        color_btn.set_tooltip_text("Farbe wählen")
        color_btn.set_size_request(self.TOOL_BTN_SIZE, self.TOOL_BTN_SIZE)
        color_btn.connect("notify::rgba", self.on_color_changed)

        self.line_widths      = [1, 2, 3, 4, 5, 6, 8, 10]
        self.font_sizes       = [12, 14, 16, 18, 20, 24, 28, 32, 36, 48]
        self.magnifier_scales = [1.5, 2.0, 2.5, 3.0, 4.0, 5.0]
        self.pixel_sizes      = [4, 6, 8, 10, 12, 16, 20, 24, 32]

        linewidth_box = self._make_value_dropdown(
            "Strichgröße", self.line_widths, "px",
            on_change=self._on_line_width_selected,
            initial=self.current_line_width)
        textsize_box = self._make_value_dropdown(
            "Schriftgröße", self.font_sizes, "pt",
            on_change=lambda v: (setattr(self, "current_text_size", float(v)),
                                 self._persist()),
            initial=self.current_text_size)
        magnifier_box = self._make_value_dropdown(
            "Lupenvergrößerung", self.magnifier_scales, "×",
            on_change=lambda v: (setattr(self, "magnifier_scale", float(v)),
                                 self._persist()),
            initial=self.magnifier_scale, fmt=":.1f")
        pixelsize_box = self._make_value_dropdown(
            "Pixelgröße", self.pixel_sizes, "px",
            on_change=lambda v: (setattr(self, "pixel_size", int(v)),
                                 self._persist()),
            initial=self.pixel_size)

        self.linewidth_dropdown = linewidth_box.get_last_child()
        self.textsize_dropdown = textsize_box.get_last_child()
        self.magnifier_dropdown = magnifier_box.get_last_child()
        self.pixelsize_dropdown = pixelsize_box.get_last_child()

        self.param_controls = {
            "linewidth": (linewidth_box, self.linewidth_dropdown),
            "textsize": (textsize_box, self.textsize_dropdown),
            "magnifier": (magnifier_box, self.magnifier_dropdown),
            "pixelsize": (pixelsize_box, self.pixelsize_dropdown),
        }

        undo_btn = make_tool_button(None, "Rückgängig",
                                    ["zurueck.png", "zurueck", "undo.png"],
                                    "edit-undo-symbolic")
        undo_btn.connect("clicked", self.on_undo_clicked)

        redo_btn = make_tool_button(None, "Wiederholen",
                                    ["vor.png", "vor", "redo.png"],
                                    "edit-redo-symbolic")
        redo_btn.connect("clicked", self.on_redo_clicked)

        toolbar = Gtk.Box(orientation=Gtk.Orientation.HORIZONTAL, spacing=6)
        toolbar.set_margin_top(6); toolbar.set_margin_bottom(6)
        toolbar.set_margin_start(8); toolbar.set_margin_end(8)
        toolbar.set_halign(Gtk.Align.CENTER)

        for w in [select_btn, line_btn, rect_btn, ellipse_btn, arrow_btn,
                  text_btn, marker_btn, freehand_btn, pixelate_btn,
                  magnifier_btn]:
            toolbar.append(w)

        toolbar.append(Gtk.Separator(orientation=Gtk.Orientation.VERTICAL))
        toolbar.append(color_btn)

        toolbar.append(Gtk.Separator(orientation=Gtk.Orientation.VERTICAL))
        toolbar.append(undo_btn)
        toolbar.append(redo_btn)

        toolbar.append(Gtk.Separator(orientation=Gtk.Orientation.VERTICAL))
        toolbar.append(linewidth_box)
        toolbar.append(textsize_box)
        toolbar.append(magnifier_box)
        toolbar.append(pixelsize_box)

        header = Adw.HeaderBar()

        back_btn = Gtk.Button.new_with_label("← Zurück")
        back_btn.set_tooltip_text("Zurück zur Auswahl")
        back_btn.connect("clicked", self._on_back_clicked)
        header.pack_start(back_btn)

        menu = Gio.Menu()
        menu.append("Ordner festlegen…", "win.set-folder")
        menu.append("Info", "win.info")
        menu_btn = Gtk.MenuButton()
        menu_btn.set_icon_name("open-menu-symbolic")
        menu_btn.set_menu_model(menu)
        header.pack_start(menu_btn)

        act_folder = Gio.SimpleAction.new("set-folder", None)
        act_folder.connect("activate", lambda a, p: self.on_set_folder())
        self.add_action(act_folder)

        act_info = Gio.SimpleAction.new("info", None)
        act_info.connect("activate", lambda a, p: self.on_info())
        self.add_action(act_info)

        save_btn = Gtk.Button.new_with_label("Speichern")
        save_btn.add_css_class("suggested-action")
        save_btn.connect("clicked", self.on_save_clicked)
        header.pack_end(save_btn)

        clipboard_btn = Gtk.Button.new_with_label("Zwischenablage")
        clipboard_btn.connect("clicked", self.on_clipboard_clicked)
        header.pack_end(clipboard_btn)

        open_with_btn = Gtk.Button.new_with_label("Öffnen mit…")
        open_with_btn.connect("clicked", self.on_open_with_clicked)
        header.pack_end(open_with_btn)

        self.drawing_area = Gtk.DrawingArea()
        self.drawing_area.set_draw_func(self.on_draw, None)
        self.drawing_area.set_size_request(
            max(1, int(self.image_width * self.zoom_level)),
            max(1, int(self.image_height * self.zoom_level)))

        click = Gtk.GestureClick()
        click.set_button(1)
        click.connect("pressed", self.on_press)
        click.connect("released", self.on_release)
        self.drawing_area.add_controller(click)

        motion = Gtk.EventControllerMotion()
        motion.connect("motion", self.on_motion)
        self.drawing_area.add_controller(motion)

        key = Gtk.EventControllerKey()
        key.connect("key-pressed", self.on_key_pressed)
        self.add_controller(key)

        scroll = Gtk.EventControllerScroll()
        scroll.set_flags(Gtk.EventControllerScrollFlags.BOTH_AXES)
        scroll.connect("scroll", self.on_scroll)
        self.drawing_area.add_controller(scroll)

        canvas_box = Gtk.Box(orientation=Gtk.Orientation.VERTICAL)
        canvas_box.append(self.drawing_area)
        canvas_box.set_halign(Gtk.Align.CENTER)
        canvas_box.set_valign(Gtk.Align.CENTER)
        canvas_box.set_hexpand(True)
        canvas_box.set_vexpand(True)

        scroll_win = Gtk.ScrolledWindow()
        scroll_win.set_child(canvas_box)
        scroll_win.set_policy(Gtk.PolicyType.AUTOMATIC, Gtk.PolicyType.AUTOMATIC)
        scroll_win.set_vexpand(True); scroll_win.set_hexpand(True)

        outer = Gtk.Box(orientation=Gtk.Orientation.VERTICAL)
        outer.append(header)
        outer.append(scroll_win)
        outer.append(toolbar)
        self.set_content(outer)

        _apply_css(
            """
            .tool-button { border-radius: 8px; padding: 0; }

            .destructive-quit-btn {
                background-color: #c62828;
                color: #ffffff;
                border: none;
            }
            .destructive-quit-btn:hover {
                background-color: #a31b1b;
                color: #ffffff;
            }

            .value-dropdown {
                border-radius: 6px;
                min-height: 32px;
                min-width: 90px;
            }
            .value-label {
                font-size: 12px;
                font-weight: bold;
                opacity: 0.9;
            }
            .param-box-active {
                border-radius: 8px;
                padding: 2px 6px;
                background-color: alpha(@accent_bg_color, 0.18);
                outline: 1px solid alpha(@accent_color, 0.65);
            }
            """,
            Gtk.STYLE_PROVIDER_PRIORITY_APPLICATION,
        )

        self.update_zoom()
        self._update_active_tool_controls()

    def _on_back_clicked(self, _btn):
        self._returning_to_start = True

        if callable(self._on_back_callback):
            self._on_back_callback()

        self.hide()

        GLib.idle_add(
            lambda: (self.close(), False)[1]
        )

    def _on_window_close_request(self, _win):
        if self._returning_to_start:
            return False
        app = self.get_application()
        if app is None:
            return False
        start_win = getattr(app, "start_window", None)
        if start_win is None:
            app.quit()
        return False

    def _find_value_index(self, values, target):
        if isinstance(target, float) and any(isinstance(x, float) for x in values):
            return next(i for i, x in enumerate(values)
                        if abs(float(x) - float(target)) < 0.01)
        if all(isinstance(x, int) for x in values):
            return values.index(int(target))
        return next(i for i, x in enumerate(values)
                    if abs(float(x) - float(target)) < 0.01)

    def _set_dropdown_value(self, dropdown, values, value):
        self._syncing_dropdowns = True
        try:
            idx = self._find_value_index(values, value)
            dropdown.set_selected(idx)
        except (ValueError, StopIteration):
            dropdown.set_selected(0)
        finally:
            self._syncing_dropdowns = False

    def _on_line_width_selected(self, value):
        if self._syncing_dropdowns:
            return
        w = float(value)
        self.current_line_width = w
        if self.current_tool in LINE_WIDTH_TOOLS:
            self.tool_line_widths[self.current_tool] = w
        self._persist()

    def _get_control_key_for_tool(self, tool_id):
        if tool_id in LINE_WIDTH_TOOLS:
            return "linewidth"
        if tool_id == Tool.TEXT:
            return "textsize"
        if tool_id == Tool.MAGNIFIER:
            return "magnifier"
        if tool_id == Tool.PIXELATE:
            return "pixelsize"
        return None

    def _update_active_tool_controls(self):
        if self.current_tool in LINE_WIDTH_TOOLS:
            tool_width = float(
                self.tool_line_widths.get(self.current_tool, self.current_line_width)
            )
            self.current_line_width = tool_width
            self._set_dropdown_value(self.linewidth_dropdown, self.line_widths, tool_width)

        active_key = self._get_control_key_for_tool(self.current_tool)
        for key, (box, dropdown) in self.param_controls.items():
            is_active = (key == active_key)
            dropdown.set_sensitive(is_active)
            box.set_opacity(1.0 if is_active else 0.5)
            if is_active:
                box.add_css_class("param-box-active")
            else:
                box.remove_css_class("param-box-active")

    def _make_value_dropdown(self, title, values, unit, on_change=None,
                             initial=None, fmt=None):
        box = Gtk.Box(orientation=Gtk.Orientation.VERTICAL, spacing=2)
        box.set_valign(Gtk.Align.CENTER)

        label = Gtk.Label()
        label.set_markup(f"<b>{title}</b>")
        label.add_css_class("value-label")
        label.set_halign(Gtk.Align.CENTER)

        options = []
        for v in values:
            if fmt == ":.1f":
                options.append(f"{v:.1f} {unit}")
            else:
                options.append(f"{v} {unit}")

        model = Gtk.StringList.new(options)
        dropdown = Gtk.DropDown.new(model, None)
        dropdown.add_css_class("value-dropdown")
        dropdown.set_size_request(90, -1)

        if initial is not None:
            try:
                idx = self._find_value_index(values, initial)
                dropdown.set_selected(idx)
            except (ValueError, StopIteration):
                dropdown.set_selected(0)

        def _on_selected(dd, _pspec):
            if self._syncing_dropdowns:
                return
            i = dd.get_selected()
            if 0 <= i < len(values):
                if on_change:
                    on_change(values[i])

        dropdown.connect("notify::selected", _on_selected)

        box.append(label)
        box.append(dropdown)
        return box

    def on_quit_clicked(self, btn):
        app = self.get_application()
        if app:
            app.quit()

    def _persist(self):
        try:
            save_tool_settings({
                "color":            self.current_color,
                "line_width":       self.current_line_width,
                "tool_line_widths": self.tool_line_widths,
                "text_size":        self.current_text_size,
                "magnifier_scale":  self.magnifier_scale,
                "pixel_size":       self.pixel_size,
                "zoom_level":       self.zoom_level,
            })
        except Exception as e:
            print(f"Konnte Einstellungen nicht speichern: {e}")

    def on_tool_toggled(self, btn, tool_id):
        if self._syncing_tools:
            return
        self._syncing_tools = True
        try:
            if btn.get_active():
                self.current_tool = tool_id
                for other_id, other_btn in self.tool_buttons.items():
                    if other_id != tool_id and other_btn.get_active():
                        other_btn.set_active(False)
            else:
                if self.current_tool == tool_id:
                    self.current_tool = None
        finally:
            self._syncing_tools = False

        if self.current_tool != Tool.SELECT:
            self.selected_shape = None
            self.moving_shape = False
        self._update_active_tool_controls()
        self.drawing_area.queue_draw()

    def on_color_changed(self, btn, _pspec):
        c = btn.get_rgba()
        self.current_color = (c.red, c.green, c.blue, c.alpha)
        self._persist()

    def on_press(self, gesture, n_press, x, y):
        if self.current_tool == Tool.SELECT:
            ix, iy = self.screen_to_image_coords(x, y)
            hit = self._hit_test(ix, iy)
            self.selected_shape = hit
            if hit is not None:
                self.moving_shape = True
                self.move_last_x = ix; self.move_last_y = iy
            self.drawing_area.queue_draw()
            return

        if self.current_tool == Tool.TEXT:
            ix, iy = self.screen_to_image_coords(x, y)
            TextInputDialog.show(self, lambda txt: self._add_text(ix, iy, txt))
            return

        if self.current_tool is None:
            return

        self.drawing = True
        self.start_x = x; self.start_y = y
        self.current_x = x; self.current_y = y
        if self.current_tool == Tool.FREEHAND:
            ix, iy = self.screen_to_image_coords(x, y)
            self.freehand_points = [(ix, iy)]
        self.drawing_area.queue_draw()

    def on_motion(self, ctrl, x, y):
        if self.moving_shape and self.selected_shape is not None:
            ix, iy = self.screen_to_image_coords(x, y)
            dx = ix - self.move_last_x; dy = iy - self.move_last_y
            self._move_shape(self.selected_shape, dx, dy)
            self.move_last_x = ix; self.move_last_y = iy
            self.drawing_area.queue_draw()
            return

        if not self.drawing:
            return
        self.current_x = x; self.current_y = y
        if self.current_tool == Tool.FREEHAND:
            ix, iy = self.screen_to_image_coords(x, y)
            self.freehand_points.append((ix, iy))
        self.drawing_area.queue_draw()

    def on_release(self, gesture, n_press, x, y):
        if self.moving_shape:
            self.moving_shape = False
            self.drawing_area.queue_draw()
            return

        if not self.drawing:
            return
        self.drawing = False

        if self.current_tool == Tool.MAGNIFIER:
            self.drawing_area.queue_draw()
            return

        if self.current_tool == Tool.FREEHAND:
            if len(self.freehand_points) > 1:
                shape = self._make_shape(
                    Tool.FREEHAND,
                    self.freehand_points[0][0], self.freehand_points[0][1],
                    self.freehand_points[-1][0], self.freehand_points[-1][1],
                    points=list(self.freehand_points))
                self.shapes.append(shape)
                self.undo_stack.append(shape)
                self.redo_stack.clear()
            self.freehand_points = []
        elif self.current_tool == Tool.PIXELATE:
            sx, sy = self.screen_to_image_coords(self.start_x, self.start_y)
            cx, cy = self.screen_to_image_coords(x, y)
            if abs(cx - sx) > 4 and abs(cy - sy) > 4:
                shape = self._make_shape(Tool.PIXELATE, sx, sy, cx, cy,
                                         pixel_size=self.pixel_size)
                self.shapes.append(shape)
                self.undo_stack.append(shape)
                self.redo_stack.clear()
        else:
            sx, sy = self.screen_to_image_coords(self.start_x, self.start_y)
            cx, cy = self.screen_to_image_coords(x, y)
            shape = self._make_shape(self.current_tool, sx, sy, cx, cy)
            self.shapes.append(shape)
            self.undo_stack.append(shape)
            self.redo_stack.clear()

        self.drawing_area.queue_draw()

    def on_key_pressed(self, ctrl, keyval, keycode, state):
        keyname = Gdk.keyval_name(keyval)
        if keyname in ("Delete", "KP_Delete", "BackSpace"):
            if self.selected_shape is not None:
                try:
                    self.shapes.remove(self.selected_shape)
                except ValueError:
                    pass
                self.selected_shape = None
                self.moving_shape = False
                self.drawing_area.queue_draw()
                return True
        if keyname == "Escape":
            if self.selected_shape is not None:
                self.selected_shape = None
                self.moving_shape = False
                self.drawing_area.queue_draw()
                return True
        return False

    def on_scroll(self, ctrl, dx, dy):
        state = ctrl.get_current_event_state()
        if not (state & Gdk.ModifierType.CONTROL_MASK):
            return False
        if dy < 0:
            self.zoom_level = min(self.max_zoom,
                                  self.zoom_level * self.zoom_factor)
        elif dy > 0:
            self.zoom_level = max(self.min_zoom,
                                  self.zoom_level / self.zoom_factor)
        self.update_zoom()
        self._persist()
        return True

    def update_zoom(self):
        w = max(1, int(self.image_width  * self.zoom_level))
        h = max(1, int(self.image_height * self.zoom_level))
        self.drawing_area.set_size_request(w, h)
        self.drawing_area.queue_draw()
        self.set_title(
            f"GuideOS Bildschirmfoto-Editor ({int(self.zoom_level*100)}%)")

    def screen_to_image_coords(self, sx, sy):
        ix = max(0, min(sx / self.zoom_level, self.image_width))
        iy = max(0, min(sy / self.zoom_level, self.image_height))
        return ix, iy

    def _shape_bbox(self, s):
        if s["type"] == Tool.TEXT:
            surface = cairo.ImageSurface(cairo.FORMAT_ARGB32, 1, 1)
            cr = cairo.Context(surface)
            cr.select_font_face("Sans", cairo.FONT_SLANT_NORMAL,
                                cairo.FONT_WEIGHT_NORMAL)
            cr.set_font_size(s.get("text_size", 24))
            ext = cr.text_extents(s.get("text") or "")
            x1 = s["x1"] + ext.x_bearing
            y1 = s["y1"] + ext.y_bearing
            return (x1, y1, x1 + ext.width, y1 + ext.height)
        if s["type"] == Tool.FREEHAND:
            pts = s.get("points") or []
            if not pts:
                return (0, 0, 0, 0)
            xs = [p[0] for p in pts]; ys = [p[1] for p in pts]
            return (min(xs), min(ys), max(xs), max(ys))
        x1, y1, x2, y2 = s["x1"], s["y1"], s["x2"], s["y2"]
        return (min(x1, x2), min(y1, y2), max(x1, x2), max(y1, y2))

    def _hit_test(self, ix, iy):
        tol = 8 / max(self.zoom_level, 0.1)
        for s in reversed(self.shapes):
            bx1, by1, bx2, by2 = self._shape_bbox(s)
            if (bx1 - tol <= ix <= bx2 + tol and
                    by1 - tol <= iy <= by2 + tol):
                return s
        return None

    def _move_shape(self, s, dx, dy):
        s["x1"] += dx; s["y1"] += dy
        s["x2"] += dx; s["y2"] += dy
        if s["type"] == Tool.FREEHAND and s.get("points"):
            s["points"] = [(p[0] + dx, p[1] + dy) for p in s["points"]]

    def on_draw(self, area, cr, width, height, user_data):
        cr.new_path()
        cr.scale(self.zoom_level, self.zoom_level)
        cr.set_source_surface(self.background_surface, 0, 0)
        cr.paint()

        for s in self.shapes:
            cr.new_path()
            self.draw_shape(cr, s)

        if self.drawing:
            cr.new_path()
            if self.current_tool == Tool.FREEHAND:
                if len(self.freehand_points) > 1:
                    self.draw_freehand_points(cr, self.freehand_points,
                                              self.current_color,
                                              self.current_line_width)
            elif self.current_tool == Tool.PIXELATE:
                sx, sy = self.screen_to_image_coords(self.start_x, self.start_y)
                cx, cy = self.screen_to_image_coords(self.current_x,
                                                     self.current_y)
                x = min(sx, cx); y = min(sy, cy)
                w = abs(cx - sx); h = abs(cy - sy)
                cr.set_source_rgba(1, 0.5, 0, 0.6)
                cr.set_line_width(2 / self.zoom_level)
                cr.set_dash([6 / self.zoom_level, 3 / self.zoom_level], 0)
                cr.rectangle(x, y, w, h); cr.stroke()
                cr.set_dash([], 0)
            elif self.current_tool == Tool.MAGNIFIER:
                sx, sy = self.screen_to_image_coords(self.start_x, self.start_y)
                cx, cy = self.screen_to_image_coords(self.current_x,
                                                     self.current_y)
                self.draw_magnifier(cr, sx, sy, cx, cy)
            elif self.current_tool not in (None, Tool.TEXT, Tool.SELECT):
                sx, sy = self.screen_to_image_coords(self.start_x, self.start_y)
                cx, cy = self.screen_to_image_coords(self.current_x,
                                                     self.current_y)
                temp = self._make_shape(self.current_tool, sx, sy, cx, cy)
                self.draw_shape(cr, temp)

        if self.selected_shape is not None:
            cr.new_path()
            bx1, by1, bx2, by2 = self._shape_bbox(self.selected_shape)
            cr.save()
            r, g, b = X11_BLUE_RGB
            cr.set_source_rgba(r, g, b, 0.95)
            cr.set_line_width(2 / self.zoom_level)
            dash = max(2, 6 / self.zoom_level)
            cr.set_dash([dash, dash * 0.6], 0)
            pad = 4 / self.zoom_level
            cr.rectangle(bx1 - pad, by1 - pad,
                         (bx2 - bx1) + 2 * pad,
                         (by2 - by1) + 2 * pad)
            cr.stroke()
            cr.restore()

        cr.new_path()

    def _pixbuf_to_surface(self, pixbuf):
        w = pixbuf.get_width(); h = pixbuf.get_height()
        surface = cairo.ImageSurface(cairo.FORMAT_ARGB32, w, h)
        cr = cairo.Context(surface)
        Gdk.cairo_set_source_pixbuf(cr, pixbuf, 0, 0)
        cr.paint()
        return surface

    def _make_shape(self, tool, x1, y1, x2, y2, text=None, points=None,
                    pixel_size=None):
        width = (
            float(self.tool_line_widths.get(tool, self.current_line_width))
            if tool in LINE_WIDTH_TOOLS
            else float(self.current_line_width)
        )
        return {
            "type": tool,
            "x1": x1, "y1": y1, "x2": x2, "y2": y2,
            "color": self.current_color,
            "width": width,
            "text": text,
            "text_size": self.current_text_size,
            "points": points,
            "pixel_size": pixel_size if pixel_size is not None
                          else self.pixel_size,
        }

    def draw_shape(self, cr, s):
        cr.set_source_rgba(*s["color"])
        if s["type"] == Tool.PIXELATE:
            self.draw_pixelate(cr, s)
        elif s["type"] == Tool.FREEHAND:
            pts = s.get("points", [])
            if len(pts) > 1:
                self.draw_freehand_points(cr, pts, s["color"], s["width"])
        elif s["type"] == Tool.MARKER:
            cr.save()
            cr.set_operator(cairo.OPERATOR_OVER)
            cr.set_line_width(s["width"] * 3)
            cr.set_line_cap(cairo.LINE_CAP_ROUND)
            cr.set_line_join(cairo.LINE_JOIN_ROUND)
            r, g, b, _ = s["color"]
            cr.set_source_rgba(r, g, b, 0.40)
            cr.move_to(s["x1"], s["y1"]); cr.line_to(s["x2"], s["y2"])
            cr.stroke()
            cr.restore()
        elif s["type"] == Tool.LINE:
            cr.set_line_width(s["width"])
            cr.move_to(s["x1"], s["y1"]); cr.line_to(s["x2"], s["y2"])
            cr.stroke()
        elif s["type"] == Tool.RECT:
            cr.set_line_width(s["width"])
            x = min(s["x1"], s["x2"]); y = min(s["y1"], s["y2"])
            w = abs(s["x2"] - s["x1"]); h = abs(s["y2"] - s["y1"])
            cr.rectangle(x, y, w, h); cr.stroke()
        elif s["type"] == Tool.ELLIPSE:
            cr.set_line_width(s["width"])
            x = (s["x1"] + s["x2"]) / 2; y = (s["y1"] + s["y2"]) / 2
            rx = abs(s["x2"] - s["x1"]) / 2; ry = abs(s["y2"] - s["y1"]) / 2
            if rx > 0 and ry > 0:
                cr.save(); cr.translate(x, y); cr.scale(rx, ry)
                cr.arc(0, 0, 1, 0, 2 * math.pi); cr.restore(); cr.stroke()
        elif s["type"] == Tool.ARROW:
            cr.set_line_width(s["width"])
            self.draw_arrow(cr, s["x1"], s["y1"], s["x2"], s["y2"], s["width"])
        elif s["type"] == Tool.TEXT and s["text"]:
            cr.set_line_width(s["width"])
            cr.select_font_face("Sans", cairo.FONT_SLANT_NORMAL,
                                cairo.FONT_WEIGHT_NORMAL)
            cr.set_font_size(s["text_size"])
            cr.move_to(s["x1"], s["y1"])
            cr.show_text(s["text"])
        cr.new_path()

    def draw_arrow(self, cr, x1, y1, x2, y2, line_width=None):
        lw = float(self.current_line_width if line_width is None else line_width)
        cr.move_to(x1, y1); cr.line_to(x2, y2); cr.stroke()
        angle = math.atan2(y2 - y1, x2 - x1)
        length = 12 + lw
        for da in (math.pi / 6, -math.pi / 6):
            a = angle + da
            cr.move_to(x2, y2)
            cr.line_to(x2 - length * math.cos(a), y2 - length * math.sin(a))
        cr.stroke()

    def draw_freehand_points(self, cr, points, color, line_width):
        if len(points) < 2:
            return
        cr.set_source_rgba(*color)
        cr.set_line_width(line_width)
        cr.set_line_cap(cairo.LINE_CAP_ROUND)
        cr.set_line_join(cairo.LINE_JOIN_ROUND)
        cr.move_to(points[0][0], points[0][1])
        for i in range(1, len(points) - 1):
            mx = (points[i][0] + points[i+1][0]) / 2
            my = (points[i][1] + points[i+1][1]) / 2
            cx, cy = points[i][0], points[i][1]
            cr.curve_to(cx, cy, cx, cy, mx, my)
        cr.line_to(points[-1][0], points[-1][1])
        cr.stroke()
        cr.set_line_cap(cairo.LINE_CAP_BUTT)
        cr.set_line_join(cairo.LINE_JOIN_MITER)

    def draw_pixelate(self, cr, s):
        x1 = int(min(s["x1"], s["x2"])); y1 = int(min(s["y1"], s["y2"]))
        x2 = int(max(s["x1"], s["x2"])); y2 = int(max(s["y1"], s["y2"]))
        ps = int(s.get("pixel_size", self.pixel_size))
        if ps < 1: ps = 1
        x1 = max(0, x1); y1 = max(0, y1)
        x2 = min(self.image_width, x2); y2 = min(self.image_height, y2)
        if x2 <= x1 or y2 <= y1:
            return
        bg = self.background_surface
        stride = bg.get_stride()
        data = bg.get_data()
        bx = x1
        while bx < x2:
            by = y1
            while by < y2:
                bx2 = min(bx + ps, x2); by2 = min(by + ps, y2)
                r_sum = g_sum = b_sum = 0; count = 0
                for py in range(by, by2):
                    for px in range(bx, bx2):
                        off = py * stride + px * 4
                        b_sum += data[off + 0]; g_sum += data[off + 1]
                        r_sum += data[off + 2]; count += 1
                if count > 0:
                    r = r_sum / count / 255.0
                    g = g_sum / count / 255.0
                    b = b_sum / count / 255.0
                    cr.set_source_rgb(r, g, b)
                    cr.rectangle(bx, by, bx2 - bx, by2 - by); cr.fill()
                by += ps
            bx += ps

    def draw_magnifier(self, cr, x1, y1, x2, y2):
        cr.new_path()
        size = 260
        cr.set_source_rgba(0, 0, 0, 0.7)
        cr.set_line_width(2 / self.zoom_level)
        cr.arc(x2, y2, size / 2, 0, 2 * math.pi); cr.stroke()
        cr.new_path()
        scale = self.magnifier_scale
        source_x = x2 - (size / 2) / scale
        source_y = y2 - (size / 2) / scale
        source_sz = size / scale
        source_x = max(0, min(source_x, self.image_width  - source_sz))
        source_y = max(0, min(source_y, self.image_height - source_sz))
        cr.save()
        cr.arc(x2, y2, size / 2 - 2, 0, 2 * math.pi); cr.clip()
        cr.translate(x2, y2); cr.scale(scale, scale)
        cr.translate(-source_x - source_sz / 2, -source_y - source_sz / 2)
        cr.set_source_surface(self.background_surface, 0, 0); cr.paint()
        for shape in self.shapes:
            cr.new_path()
            self.draw_shape(cr, shape)
        cr.restore()
        cr.new_path()
        cr.set_source_rgba(1, 0, 0, 0.8)
        cr.set_line_width(2 / self.zoom_level)
        cr.move_to(x2, y2 - 12); cr.line_to(x2, y2 + 12)
        cr.move_to(x2 - 12, y2); cr.line_to(x2 + 12, y2)
        cr.stroke()
        cr.new_path()

    def _add_text(self, x, y, text):
        shape = self._make_shape(Tool.TEXT, x, y, x, y, text=text)
        self.shapes.append(shape)
        self.undo_stack.append(shape)
        self.redo_stack.clear()
        self.drawing_area.queue_draw()

    def on_undo_clicked(self, btn):
        if self.shapes:
            self.redo_stack.append(self.shapes.pop())
            self.drawing_area.queue_draw()

    def on_redo_clicked(self, btn):
        if self.redo_stack:
            self.shapes.append(self.redo_stack.pop())
            self.drawing_area.queue_draw()

    def _render_to_surface(self):
        surface = cairo.ImageSurface(cairo.FORMAT_ARGB32,
                                     self.image_width, self.image_height)
        cr = cairo.Context(surface)
        cr.new_path()
        cr.set_source_surface(self.background_surface, 0, 0)
        cr.paint()
        for shape in self.shapes:
            cr.new_path()
            self.draw_shape(cr, shape)
        return surface

    def _surface_to_png_bytes(self, surface):
        buf = io.BytesIO()
        surface.write_to_png(buf)
        return buf.getvalue()

    def on_save_clicked(self, btn):
        dialog = Gtk.FileDialog()
        dialog.set_title("Bild speichern")
        dialog.set_initial_name(
            f"screenshot_{datetime.now().strftime('%Y%m%d_%H%M%S')}.png")
        if self.save_folder and os.path.isdir(self.save_folder):
            try:
                dialog.set_initial_folder(
                    Gio.File.new_for_path(self.save_folder))
            except Exception:
                pass

        def on_save(d, result):
            try:
                file = d.save_finish(result)
            except GLib.Error as e:
                print(f"Speichern abgebrochen: {e.message}")
                return
            path = file.get_path()
            if not path.lower().endswith(".png"):
                path += ".png"
            self._render_to_surface().write_to_png(path)
            print(f"✔ Gespeichert: {path}")

        dialog.save(self, None, on_save)

    def on_clipboard_clicked(self, btn):
        try:
            surface = self._render_to_surface()
            data = self._surface_to_png_bytes(surface)
            gbytes = GLib.Bytes.new(data)
            provider = Gdk.ContentProvider.new_for_bytes("image/png", gbytes)
            clipboard = Gdk.Display.get_default().get_clipboard()
            clipboard.set(provider)
            print("✔ In Zwischenablage kopiert")
        except Exception as e:
            print(f"✘ Fehler beim Kopieren: {e}")

    def on_set_folder(self):
        dialog = Gtk.FileDialog()
        dialog.set_title("Speicherordner festlegen")
        if self.save_folder and os.path.isdir(self.save_folder):
            try:
                dialog.set_initial_folder(
                    Gio.File.new_for_path(self.save_folder))
            except Exception:
                pass

        def on_folder(d, result):
            try:
                folder = d.select_folder_finish(result)
            except GLib.Error as e:
                print(f"Auswahl abgebrochen: {e.message}")
                return
            path = folder.get_path()
            if path and os.path.isdir(path):
                self.save_folder = path
                save_save_folder(path)
                print(f"✔ Speicherordner: {path}")

        dialog.select_folder(self, None, on_folder)

    def on_info(self):
        dlg = Adw.MessageDialog(
            transient_for=self, modal=True,
            heading="GuideOS Bildschirmfoto-Editor",
            body=(
                "Werkzeuge:\n"
                "• Linie, Rechteck, Kreis, Pfeil, Text\n"
                "• Marker, Freihand, Verpixeln, Lupe\n\n"
                "Auswahl / Verschieben:\n"
                "• Auswahl-Werkzeug aktivieren (Pfeil-Symbol)\n"
                "• Auf ein Element klicken, um es auszuwählen\n"
                "• Mit gedrückter Maustaste verschieben\n"
                "• Entf löscht das Element, ESC hebt die Auswahl auf\n\n"
                "Zoom: Strg + Mausrad"))
        dlg.add_response("close", "Schließen")
        dlg.set_default_response("close")
        dlg.set_close_response("close")
        dlg.present()

    def on_open_with_clicked(self, btn):
        if self.installed_apps is None:
            print("→ Suche installierte Programme…")
            self.installed_apps = find_installed_image_apps()
            print(f"✔ {len(self.installed_apps)} Programme gefunden")

        popover = Gtk.Popover()
        popover.set_parent(btn)
        box = Gtk.Box(orientation=Gtk.Orientation.VERTICAL, spacing=4)
        box.set_margin_top(8); box.set_margin_bottom(8)
        box.set_margin_start(8); box.set_margin_end(8)

        title = Gtk.Label()
        if self.installed_apps:
            title.set_markup(
                f"<b>Installierte Programme ({len(self.installed_apps)})</b>")
        else:
            title.set_markup("<b>Programm auswählen</b>")
        title.set_halign(Gtk.Align.START)
        box.append(title)

        scrolled = Gtk.ScrolledWindow()
        scrolled.set_policy(Gtk.PolicyType.NEVER, Gtk.PolicyType.AUTOMATIC)
        scrolled.set_min_content_height(200)
        scrolled.set_max_content_height(400)

        apps_box = Gtk.Box(orientation=Gtk.Orientation.VERTICAL, spacing=2)

        if self.installed_apps:
            for app_name, app_path, icon in sorted(self.installed_apps,
                                                    key=lambda x: x[0]):
                row = Gtk.Button()
                row.set_halign(Gtk.Align.FILL)
                hbox = Gtk.Box(orientation=Gtk.Orientation.HORIZONTAL,
                               spacing=10)
                hbox.set_margin_start(6); hbox.set_margin_end(6)
                if icon:
                    img = Gtk.Image.new_from_pixbuf(icon)
                else:
                    img = Gtk.Image.new_from_icon_name(
                        "image-x-generic-symbolic")
                hbox.append(img)
                lbl = Gtk.Label(label=app_name)
                lbl.set_halign(Gtk.Align.START)
                hbox.append(lbl)
                row.set_child(hbox)
                row.set_tooltip_text(app_path)
                row.connect("clicked",
                            lambda _b, cmd=app_path, nm=app_name, p=popover:
                            self._open_with(cmd, nm, p))
                apps_box.append(row)
        else:
            info = Gtk.Label()
            info.set_markup("<i>Keine bekannten Programme gefunden.</i>")
            apps_box.append(info)

        scrolled.set_child(apps_box)
        box.append(scrolled)

        if self.default_app_name:
            last = Gtk.Label()
            last.set_markup(f"<i>Zuletzt: {self.default_app_name}</i>")
            last.set_halign(Gtk.Align.START)
            box.append(last)

        popover.set_child(box)
        popover.popup()

    def _open_with(self, command, app_name, popover):
        popover.popdown()
        try:
            surface = self._render_to_surface()
            fd, tmp = tempfile.mkstemp(suffix=".png", prefix="gs_open_")
            os.close(fd)
            surface.write_to_png(tmp)
            subprocess.Popen([command, tmp])
            save_default_app(command, app_name)
            self.default_app_path = command
            self.default_app_name = app_name
            print(f"→ Geöffnet mit {app_name}: {tmp}")
        except Exception as e:
            print(f"✘ Fehler beim Öffnen: {e}")

# ==============================================================================
#  COUNTDOWN-OVERLAY (Timer für Screenshots)
# ==============================================================================

class CountdownOverlay(Gtk.Window):
    def __init__(self, seconds, parent=None, **kwargs):
        super().__init__(**kwargs)
        self.set_decorated(False)
        self.set_resizable(False)
        self.set_modal(True)
        if parent is not None:
            self.set_transient_for(parent)
        self.set_default_size(180, 180)

        self.remaining = seconds
        self.area = Gtk.DrawingArea()
        self.area.set_draw_func(self._draw, None)
        self.area.set_hexpand(True); self.area.set_vexpand(True)
        self.set_child(self.area)

    def _draw(self, area, cr, w, h, data):
        r, g, b = X11_BLUE_RGB
        cr.new_path()
        cx, cy = w / 2, h / 2
        radius = min(w, h) / 2 - 8
        cr.set_source_rgba(0, 0, 0, 0.75)
        cr.arc(cx, cy, radius, 0, 2 * math.pi); cr.fill()
        cr.set_source_rgba(r, g, b, 1.0)
        cr.set_line_width(5)
        cr.arc(cx, cy, radius, 0, 2 * math.pi); cr.stroke()
        cr.set_source_rgba(1, 1, 1, 1)
        cr.select_font_face("Sans", cairo.FONT_SLANT_NORMAL,
                            cairo.FONT_WEIGHT_BOLD)
        cr.set_font_size(80)
        text = str(self.remaining)
        ext = cr.text_extents(text)
        cr.move_to(cx - ext.width / 2 - ext.x_bearing,
                   cy - ext.height / 2 - ext.y_bearing)
        cr.show_text(text)

    def set_remaining(self, secs):
        self.remaining = secs
        self.area.queue_draw()

# ==============================================================================
#  START-FENSTER (Auswahl des Modus)
# ==============================================================================

class StartWindow(Adw.ApplicationWindow):
    def __init__(self, **kwargs):
        super().__init__(**kwargs)
        self.set_title("GuideOS Bildschirmfoto-Editor")
        _attach_window_state_persistence(self, "start")
        self.connect("close-request", self._on_window_close_request)

        icon_path = load_program_icon()
        if icon_path:
            try:
                self.set_icon_name(icon_path)
            except Exception:
                pass

        self.timer_delay = load_timer_setting()
        self._countdown_overlay = None
        self._countdown_source_id = None
        self._active_editor = None

        header = Adw.HeaderBar()

        menu = Gio.Menu()
        menu.append("Ordner festlegen…", "win.set-folder")
        menu.append("Info", "win.info")
        menu_btn = Gtk.MenuButton()
        menu_btn.set_icon_name("open-menu-symbolic")
        menu_btn.set_menu_model(menu)
        header.pack_end(menu_btn)

        act_folder = Gio.SimpleAction.new("set-folder", None)
        act_folder.connect("activate",
                           lambda a, p: self.on_set_folder_clicked(None))
        self.add_action(act_folder)

        act_info = Gio.SimpleAction.new("info", None)
        act_info.connect("activate", lambda a, p: self.on_info())
        self.add_action(act_info)

        title = Gtk.Label()
        title.set_markup("<b>Was möchtest du aufnehmen?</b>")
        title.set_halign(Gtk.Align.CENTER)
        title.set_justify(Gtk.Justification.CENTER)
        title.set_margin_top(12); title.set_margin_bottom(12)

        def _make_mode_button(icon_name, heading_text, sub_text, suggested=False):
            btn = Gtk.Button()
            if suggested:
                btn.add_css_class("suggested-action")
            btn.add_css_class("pill")
            btn.set_size_request(340, 56)
            btn.set_halign(Gtk.Align.CENTER)

            hb = Gtk.Box(orientation=Gtk.Orientation.HORIZONTAL, spacing=12)
            hb.set_halign(Gtk.Align.CENTER)
            hb.set_valign(Gtk.Align.CENTER)
            hb.set_margin_start(16); hb.set_margin_end(16)

            img = Gtk.Image.new_from_icon_name(icon_name)
            img.set_pixel_size(28)

            lbl = Gtk.Label()
            lbl.set_markup(f"<b>{heading_text}</b>\n<small>{sub_text}</small>")
            lbl.set_halign(Gtk.Align.START)

            hb.append(img)
            hb.append(lbl)
            btn.set_child(hb)
            return btn

        btn_area = _make_mode_button(
            "view-fullscreen-symbolic",
            "Bereich auswählen",
            "Mit der Maus aufziehen",
            suggested=True,
        )
        btn_area.connect("clicked", self.on_area_clicked)

        btn_full = _make_mode_button(
            "video-display-symbolic",
            "Ganzer Bildschirm",
            "Alle Monitore zusammen",
            suggested=False,
        )
        btn_full.connect("clicked", self.on_fullscreen_clicked)

        btn_win = _make_mode_button(
            "window-symbolic",
            "Aktives Fenster",
            "Das gerade fokussierte Fenster",
            suggested=False,
        )
        btn_win.connect("clicked", self.on_window_clicked)
        self.btn_win = btn_win
        if is_wayland_session():
            btn_win.set_visible(False)

        timer_box = Gtk.Box(orientation=Gtk.Orientation.HORIZONTAL, spacing=10)
        timer_box.set_halign(Gtk.Align.CENTER)
        timer_box.set_margin_top(8)
        timer_icon = Gtk.Image.new_from_icon_name("alarm-symbolic")
        timer_box.append(timer_icon)
        timer_label = Gtk.Label()
        timer_label.set_markup("<b>Timer:</b>")
        timer_label.set_halign(Gtk.Align.CENTER)
        timer_box.append(timer_label)

        self.timer_combo = Gtk.DropDown.new_from_strings(
            ["Sofort", "3 Sekunden", "5 Sekunden", "10 Sekunden"])
        timer_map = {0: 0, 3: 1, 5: 2, 10: 3}
        self.timer_combo.set_selected(timer_map.get(self.timer_delay, 0))
        self.timer_combo.connect("notify::selected", self.on_timer_changed)
        timer_box.append(self.timer_combo)

        info = Gtk.Label()
        info.set_markup(
            "<small>Bereich per Maus aufziehen – wird beim Loslassen "
            "übernommen.\nIm Editor: Strg + Mausrad zum Zoomen.</small>")
        info.add_css_class("dim-label")
        info.set_halign(Gtk.Align.CENTER)
        info.set_justify(Gtk.Justification.CENTER)
        info.set_margin_top(4)

        current_folder = load_save_folder() or "—"
        self.folder_label = Gtk.Label()
        self.folder_label.set_markup(
            f"<small>Screenshots werden gespeichert in: "
            f"<tt>{current_folder}</tt></small>")
        self.folder_label.add_css_class("dim-label")
        self.folder_label.set_selectable(True)
        self.folder_label.set_halign(Gtk.Align.CENTER)
        self.folder_label.set_justify(Gtk.Justification.CENTER)
        self.folder_label.set_wrap(True)
        self.folder_label.set_margin_top(12)

        quit_btn = Gtk.Button.new_with_label("Beenden")
        quit_btn.add_css_class("destructive-quit-btn")
        quit_btn.add_css_class("pill")
        quit_btn.set_size_request(160, 42)
        quit_btn.set_halign(Gtk.Align.CENTER)
        quit_btn.set_margin_top(16)
        quit_btn.connect("clicked", self.on_quit_clicked)

        main_box = Gtk.Box(orientation=Gtk.Orientation.VERTICAL, spacing=10)
        main_box.set_halign(Gtk.Align.CENTER)
        main_box.set_valign(Gtk.Align.CENTER)
        main_box.set_vexpand(True)
        main_box.set_margin_top(12); main_box.set_margin_bottom(24)
        main_box.set_margin_start(20); main_box.set_margin_end(20)
        main_box.append(title)
        main_box.append(btn_area)
        main_box.append(btn_full)
        main_box.append(btn_win)
        main_box.append(timer_box)
        main_box.append(info)
        main_box.append(self.folder_label)
        main_box.append(quit_btn)

        vbox = Gtk.Box(orientation=Gtk.Orientation.VERTICAL)
        vbox.append(header)
        vbox.append(main_box)
        self.set_content(vbox)

    def _on_window_close_request(self, _win):
        app = self.get_application()
        if app:
            app.quit()
        return False

    def on_quit_clicked(self, btn):
        app = self.get_application()
        if app:
            app.quit()

    def on_set_folder_clicked(self, btn):
        dialog = Gtk.FileDialog()
        dialog.set_title("Standard-Ordner für Screenshots festlegen")
        current = load_save_folder()
        if current and os.path.isdir(current):
            try:
                dialog.set_initial_folder(Gio.File.new_for_path(current))
            except Exception:
                pass

        def on_folder(d, result):
            try:
                folder = d.select_folder_finish(result)
            except GLib.Error as e:
                print(f"Auswahl abgebrochen: {e.message}")
                return
            path = folder.get_path()
            if path and os.path.isdir(path):
                save_save_folder(path)
                self.folder_label.set_markup(
                    f"<small>Screenshots werden gespeichert in: "
                    f"<tt>{path}</tt></small>")
                print(f"✔ Standard-Speicherordner: {path}")

        dialog.select_folder(self, None, on_folder)

    def on_info(self):
        dlg = Adw.MessageDialog(
            transient_for=self, modal=True,
            heading="GuideOS Bildschirmfoto-Editor",
            body=(
                "Bereich auswählen:\n"
                "• Mit der Maus einen Bereich aufziehen\n"
                "• Auswahl wird beim Loslassen direkt übernommen\n"
                "• ESC bricht ab\n\n"
                "Ganzer Bildschirm:\n"
                "• Nimmt alle Monitore zusammen auf\n\n"
                "Aktives Fenster:\n"
                "• Erfasst das gerade fokussierte Fenster (inkl. Dekoration)\n\n"
                "Timer:\n"
                "• 0 / 3 / 5 / 10 Sekunden Verzögerung"))
        dlg.add_response("close", "Schließen")
        dlg.set_default_response("close")
        dlg.set_close_response("close")
        dlg.present()

    def on_timer_changed(self, dropdown, _pspec):
        idx = dropdown.get_selected()
        delay = [0, 3, 5, 10][idx] if 0 <= idx < 4 else 0
        self.timer_delay = delay
        save_timer_setting(delay)

    def _reset_timer(self):
        self.timer_delay = 0
        if self.timer_combo.get_selected() != 0:
            self.timer_combo.set_selected(0)
        save_timer_setting(0)

    def _start_countdown(self, callback):
        if self.timer_delay <= 0:
            GLib.idle_add(callback)
            return
        self._countdown_overlay = CountdownOverlay(self.timer_delay,
                                                   parent=self)
        self._countdown_overlay.present()

        remaining = self.timer_delay

        def _tick():
            nonlocal remaining
            remaining -= 1
            if remaining > 0:
                if self._countdown_overlay:
                    self._countdown_overlay.set_remaining(remaining)
                return True
            else:
                if self._countdown_overlay:
                    self._countdown_overlay.close()
                    self._countdown_overlay = None
                GLib.timeout_add(150, lambda: (callback(), False)[1])
                return False

        self._countdown_source_id = GLib.timeout_add(1000, _tick)

    def return_from_editor(self):
        self._active_editor = None

        try:
            self.set_visible(True)
            self.present()
            self.grab_focus()
        except Exception as e:
            print(f"⚠ return_from_editor: {e}")

    def _open_editor(self, pixbuf):
        if pixbuf is None:
            print("✘ Aufnahme fehlgeschlagen")
            self.set_visible(True)
            self.present()
            return

        self._reset_timer()

        try:
            editor = EditorWindow(
                image_pixbuf=pixbuf,
                application=self.get_application(),
                on_back=self.return_from_editor,
            )
        except Exception as e:
            print(f"✘ Editor konnte nicht geöffnet werden: {e}")
            self.set_visible(True)
            self.present()
            return

        self._active_editor = editor

        def _on_editor_destroy(*_):
            if self._active_editor is editor:
                self._active_editor = None
                self.return_from_editor()

        editor.connect("destroy", _on_editor_destroy)

        editor.present()
        self.set_visible(False)

    def on_area_clicked(self, btn):
        self.set_visible(False)

        def _run_selector():
            bg_pb = ScreenshotEngine.capture_fullscreen() if is_wayland_session() else None
            selector = AreaSelectorWindow(parent=self, bg_pixbuf=bg_pb)

            def _finished(rect):
                area_w = selector.area.get_width()
                area_h = selector.area.get_height()
                selector.close()
                if rect is None:
                    self.set_visible(True)
                    return

                x, y, w, h = rect
                print(f"→ Auswahl (Overlay): x={x} y={y} w={w} h={h} (Fläche {area_w}×{area_h})")

                def _do_capture():
                    def _cap():
                        try:
                            if is_wayland_session():
                                base_pb = bg_pb if bg_pb is not None else ScreenshotEngine._wayland_capture()
                                pb = ScreenshotEngine._crop_pixbuf_normalized(
                                    base_pb, x, y, w, h, area_w, area_h
                                )
                                if pb is not None:
                                    print(f"✔ Aufnahme (Wayland Bereich): {pb.get_width()}x{pb.get_height()}")
                            else:
                                display = Gdk.Display.get_default()
                                scale = 1
                                if display:
                                    monitors = display.get_monitors()
                                    if monitors.get_n_items() > 0:
                                        scale = monitors.get_item(0).get_scale_factor()
                                x_corr = max(0.0, x + X11_AREA_X_OFFSET_PX)
                                y_corr = max(0.0, y + X11_AREA_Y_OFFSET_PX)
                                pb = ScreenshotEngine.capture_area(
                                    int(round(x_corr * scale)),
                                    int(round(y_corr * scale)),
                                    int(round(w * scale)),
                                    int(round(h * scale)),
                                )
                            self._open_editor(pb)
                        except Exception as e:
                            print(f"✘ Fehler bei der Bereichsaufnahme: {e}")
                            self.set_visible(True)
                            self.present()
                        return False
                    GLib.timeout_add(150, _cap)

                self._start_countdown(_do_capture)

            selector.on_finish = _finished
            selector.present()
            return False

        GLib.timeout_add(200, _run_selector)

    def on_fullscreen_clicked(self, btn):
        self.set_visible(False)

        def _do_capture():
            def _cap():
                try:
                    pb = ScreenshotEngine.capture_fullscreen()
                    self._open_editor(pb)
                except Exception as e:
                    print(f"✘ Fehler bei der Vollbildaufnahme: {e}")
                    self.set_visible(True)
                    self.present()
                return False
            GLib.timeout_add(350, _cap)

        self._start_countdown(_do_capture)

    def on_window_clicked(self, btn):
        self.set_visible(False)

        def _do_capture():
            def _cap():
                try:
                    pb = ScreenshotEngine.capture_active_window()
                    self._open_editor(pb)
                except Exception as e:
                    print(f"✘ Fehler bei der Fensteraufnahme: {e}")
                    self.set_visible(True)
                    self.present()
                return False
            GLib.timeout_add(500, _cap)

        self._start_countdown(_do_capture)

# ==============================================================================
#  APP-EINSTIEGSPUNKT
# ==============================================================================

class GuideOSApp(Adw.Application):
    def __init__(self):
        super().__init__(application_id=APP_ID)
        self.start_window = None

    def do_activate(self):
        if self.start_window is None:
            self.start_window = StartWindow(application=self)
        self.start_window.set_visible(True)
        self.start_window.present()


def main():
    app = GuideOSApp()
    return app.run(sys.argv)


if __name__ == "__main__":
    sys.exit(main())
