# prototyp
prototyp
```
import time
from datetime import date, datetime, timedelta

import pandas as pd
import streamlit as st

# ==============================================================================
# KONFIGURACJA STRONY
# ==============================================================================
st.set_page_config(
    page_title="PKO Bank Polski – Centrum Spraw i Dokumentów 2027",
    page_icon="🔴",
    layout="wide",
    initial_sidebar_state="expanded",
)


# ==============================================================================
# DYNAMICZNY SYSTEM DESIGNU PKO BP 2026/2027 (TRYB JASNY / CIEMNY + WCAG 2.2)
# ==============================================================================
def inject_theme_css(dark_mode: bool, simple_mode: bool):
    if dark_mode:
        palette = {
            "bg": "#11141A",
            "surface": "#1A1E26",
            "surface_alt": "#222834",
            "sidebar_bg": "#151921",
            "border": "#2A313D",
            "text": "#F3F5F8",
            "text_muted": "#A9B4C4",
            "primary": "#70A8FF",
            "primary_hover": "#8FB9FF",
            "primary_text": "#0B1220",
            "brand_bar_bg": "#1A1E26",
            "brand_bar_border": "#2A313D",
            "red_accent": "#FF4D5E",
            "red_text": "#FF808C",
            "red_bg": "#2B161B",
            "red_border": "#6B242F",
            "green_text": "#6EE7A0",
            "green_bg": "#12291E",
            "green_border": "#21593D",
            "amber_text": "#FCD36D",
            "amber_bg": "#2B2212",
            "amber_border": "#6B4F17",
            "blue_text": "#9BC2FF",
            "blue_bg": "#15233B",
            "blue_border": "#274472",
            "trust_bg": "#152030",
            "pdf_bg": "#13171F",
            "pdf_hl_bg": "#3A2C0F",
            "pdf_hl_border": "#FCD36D",
            "shadow": "0 4px 16px rgba(0, 0, 0, 0.35)",
        }
    else:
        palette = {
            "bg": "#F6F7F9",
            "surface": "#FFFFFF",
            "surface_alt": "#F1F4F8",
            "sidebar_bg": "#FFFFFF",
            "border": "#E2E8F0",
            "text": "#111318",
            "text_muted": "#4B5565",
            "primary": "#003574",
            "primary_hover": "#002654",
            "primary_text": "#FFFFFF",
            "brand_bar_bg": "#FFFFFF",
            "brand_bar_border": "#E2E8F0",
            "red_accent": "#E2001A",
            "red_text": "#9F1222",
            "red_bg": "#FDF2F3",
            "red_border": "#F3C1C7",
            "green_text": "#116631",
            "green_bg": "#ECF8F1",
            "green_border": "#B7E4C7",
            "amber_text": "#7C4A03",
            "amber_bg": "#FFF8E6",
            "amber_border": "#F5D58E",
            "blue_text": "#003574",
            "blue_bg": "#EEF4FC",
            "blue_border": "#C5DBF5",
            "trust_bg": "#F0F5FC",
            "pdf_bg": "#FAFBFD",
            "pdf_hl_bg": "#FFF4CC",
            "pdf_hl_border": "#D97706",
            "shadow": "0 2px 10px rgba(17, 19, 24, 0.05)",
        }

    base_font = "17px" if simple_mode else "15px"
    btn_pad = "0.75rem 1.2rem" if simple_mode else "0.52rem 1rem"
    card_pad = "22px" if simple_mode else "18px"

    css = f"""
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap');

        html, body, .stApp {{
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            font-size: {base_font};
            background-color: {palette['bg']} !important;
            color: {palette['text']} !important;
        }}

        [data-testid="stHeader"] {{
            background-color: transparent !important;
        }}

        [data-testid="stSidebar"] {{
            background-color: {palette['sidebar_bg']} !important;
            border-right: 1px solid {palette['border']};
        }}
        [data-testid="stSidebar"] * {{
            color: {palette['text']} !important;
        }}

        /* Spójna czytelność tekstu w obu trybach */
        .stMarkdown, .stMarkdown p, .stMarkdown li, label, .stCaption, [data-testid="stMetricLabel"] {{
            color: {palette['text']} !important;
        }}
        .stCaption, [data-testid="stMetricLabel"] {{
            color: {palette['text_muted']} !important;
        }}
        [data-testid="stMetricValue"] {{
            color: {palette['text']} !important;
            font-weight: 700 !important;
            letter-spacing: -0.02em;
        }}

        /* Kontenery z obramowaniem */
        [data-testid="stVerticalBlockBorderWrapper"] {{
            background-color: {palette['surface']} !important;
            border: 1px solid {palette['border']} !important;
            border-radius: 14px !important;
            box-shadow: {palette['shadow']};
        }}

        /* Przyciski (WCAG 2.2 >=24px cel dotykowy + wysoki kontrast) */
        div.stButton > button {{
            min-height: 42px;
            padding: {btn_pad};
            border-radius: 10px !important;
            font-weight: 600 !important;
            transition: all 0.15s ease;
        }}
        div.stButton > button[kind="primary"] {{
            background-color: {palette['primary']} !important;
            border: 1px solid {palette['primary']} !important;
            color: {palette['primary_text']} !important;
        }}
        div.stButton > button[kind="primary"] * {{
            color: {palette['primary_text']} !important;
        }}
        div.stButton > button[kind="primary"]:hover {{
            background-color: {palette['primary_hover']} !important;
            border-color: {palette['primary_hover']} !important;
        }}
        div.stButton > button[kind="secondary"] {{
            background-color: {palette['surface']} !important;
            border: 1px solid {palette['border']} !important;
            color: {palette['text']} !important;
        }}
        div.stButton > button[kind="secondary"]:hover {{
            border-color: {palette['primary']} !important;
            color: {palette['primary']} !important;
        }}

        /* Zakładki */
        button[data-baseweb="tab"] {{
            color: {palette['text_muted']} !important;
            font-weight: 600 !important;
            padding-top: 10px !important;
            padding-bottom: 10px !important;
        }}
        button[data-baseweb="tab"][aria-selected="true"] {{
            color: {palette['primary']} !important;
            border-bottom-color: {palette['primary']} !important;
        }}

        /* PKO BP 2026 Top Bar (Serwis internetowy) */
        .pko-topbar {{
            background-color: {palette['brand_bar_bg']};
            border: 1px solid {palette['brand_bar_border']};
            border-radius: 14px;
            padding: 14px 20px;
            margin-bottom: 16px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            flex-wrap: wrap;
            gap: 12px;
            box-shadow: {palette['shadow']};
        }}
        .pko-logo {{
            display: inline-flex;
            align-items: center;
            gap: 8px;
            font-weight: 800;
            font-size: 1.18rem;
            letter-spacing: -0.02em;
            color: {palette['text']};
        }}
        .pko-dot {{
            width: 11px;
            height: 11px;
            border-radius: 50%;
            background-color: {palette['red_accent']};
            display: inline-block;
            margin-left: -4px;
            margin-bottom: -6px;
        }}
        .pko-logo-sub {{
            font-weight: 500;
            font-size: 0.92rem;
            color: {palette['text_muted']};
            margin-left: 4px;
        }}
        .pko-nav-links {{
            display: flex;
            gap: 18px;
            flex-wrap: wrap;
            font-size: 0.88rem;
            font-weight: 500;
            color: {palette['text_muted']};
        }}
        .pko-nav-active {{
            color: {palette['primary']};
            font-weight: 700;
            border-bottom: 2px solid {palette['red_accent']};
            padding-bottom: 2px;
        }}

        /* Hero Hubu */
        .hub-hero {{
            background-color: {palette['surface']};
            border: 1px solid {palette['border']};
            border-left: 5px solid {palette['primary']};
            border-radius: 14px;
            padding: {card_pad};
            margin-bottom: 16px;
            box-shadow: {palette['shadow']};
        }}
        .hub-hero h2 {{
            margin: 0;
            font-size: 1.4rem;
            font-weight: 700;
            color: {palette['text']} !important;
            letter-spacing: -0.02em;
        }}
        .hub-hero p {{
            margin: 5px 0 0 0;
            font-size: 0.93rem;
            color: {palette['text_muted']} !important;
        }}

        /* Pasek zaufania antyphishingowego */
        .trust-bar {{
            background-color: {palette['trust_bg']};
            border: 1px solid {palette['blue_border']};
            color: {palette['blue_text']};
            border-radius: 10px;
            padding: 10px 14px;
            font-size: 0.85rem;
            font-weight: 500;
            margin-bottom: 16px;
            display: flex;
            align-items: center;
            gap: 8px;
        }}

        /* Karta "Wymaga Twojej uwagi" */
        .attention-card {{
            background-color: {palette['red_bg']};
            border: 1.5px solid {palette['red_border']};
            border-left: 5px solid {palette['red_accent']};
            border-radius: 14px;
            padding: {card_pad};
            margin-bottom: 18px;
        }}
        .attention-hdr {{
            color: {palette['red_text']};
            font-weight: 700;
            font-size: 1.02rem;
            margin-bottom: 4px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            flex-wrap: wrap;
            gap: 8px;
        }}

        /* Karty spraw */
        .pko-card {{
            background-color: {palette['surface']};
            border: 1px solid {palette['border']};
            border-radius: 14px;
            padding: {card_pad};
            margin-bottom: 12px;
            box-shadow: {palette['shadow']};
        }}
        .pko-card-selected {{
            border: 2px solid {palette['primary']};
        }}

        /* Pigułki semantyczne (ikona + kolor + tekst, nigdy sam kolor) */
        .pill {{
            display: inline-flex;
            align-items: center;
            gap: 5px;
            padding: 4px 10px;
            border-radius: 999px;
            font-size: 0.78rem;
            font-weight: 700;
            line-height: 1.2;
        }}
        .pill-urgent {{ background-color: {palette['red_bg']}; color: {palette['red_text']}; border: 1px solid {palette['red_border']}; }}
        .pill-fix    {{ background-color: {palette['amber_bg']}; color: {palette['amber_text']}; border: 1px solid {palette['amber_border']}; }}
        .pill-review {{ background-color: {palette['blue_bg']}; color: {palette['blue_text']}; border: 1px solid {palette['blue_border']}; }}
        .pill-done   {{ background-color: {palette['green_bg']}; color: {palette['green_text']}; border: 1px solid {palette['green_border']}; }}
        .pill-ai     {{ background-color: {palette['blue_bg']}; color: {palette['blue_text']}; border: 1px dashed {palette['primary']}; }}

        /* Kurierski tracker (efekt Wise) */
        .wise-tracker {{
            display: flex;
            justify-content: space-between;
            gap: 6px;
            margin: 12px 0 8px 0;
            flex-wrap: wrap;
        }}
        .wise-step {{
            flex: 1;
            min-width: 85px;
            text-align: center;
            padding: 7px 6px;
            border-radius: 8px;
            font-size: 0.76rem;
            font-weight: 600;
            background-color: {palette['surface_alt']};
            color: {palette['text_muted']};
            border: 1px solid {palette['border']};
        }}
        .wise-done {{
            background-color: {palette['green_bg']};
            color: {palette['green_text']};
            border-color: {palette['green_border']};
        }}
        .wise-active {{
            background-color: {palette['primary']};
            color: {palette['primary_text']};
            border-color: {palette['primary']};
        }}
        .wise-warn {{
            background-color: {palette['amber_bg']};
            color: {palette['amber_text']};
            border-color: {palette['amber_border']};
        }}

        /* Karta Zero-Upload (wyraźna przewaga wizualna nad Fallback) */
        .zero-upload-card {{
            background-color: {palette['blue_bg']};
            border: 1.5px solid {palette['primary']};
            border-radius: 14px;
            padding: 16px;
            margin: 10px 0;
        }}

        /* Ramki compliance (RODO art. 9, prywatność współkredytobiorców, AI Act) */
        .shield-box {{
            background-color: {palette['surface_alt']};
            border: 1.5px dashed {palette['primary']};
            border-radius: 12px;
            padding: 14px 16px;
            margin: 10px 0;
            color: {palette['text']};
            font-size: 0.9rem;
        }}
        .rbac-shield {{
            background-color: {palette['red_bg']};
            border: 1.5px dashed {palette['red_border']};
            border-radius: 12px;
            padding: 14px 16px;
            color: {palette['red_text']};
            font-size: 0.9rem;
        }}
        .ai-disclosure {{
            background-color: {palette['blue_bg']};
            border: 1px solid {palette['blue_border']};
            border-radius: 10px;
            padding: 10px 14px;
            margin-bottom: 10px;
            font-size: 0.86rem;
            color: {palette['blue_text']};
            font-weight: 600;
        }}

        /* Symulowany podgląd dokumentu PDF w kokpicie analityka */
        .pdf-preview {{
            background-color: {palette['pdf_bg']};
            border: 1px solid {palette['border']};
            border-radius: 12px;
            padding: 16px;
            font-family: 'Inter', sans-serif;
            font-size: 0.86rem;
            line-height: 1.55;
        }}
        .pdf-highlight {{
            background-color: {palette['pdf_hl_bg']};
            border-left: 4px solid {palette['pdf_hl_border']};
            padding: 8px 10px;
            border-radius: 6px;
            margin: 8px 0;
            font-weight: 600;
        }}

        /* Ramka telefonu + dolna nawigacja aplikacji mobilnej PKO (2026) */
        .mobile-shell-top {{
            background-color: {palette['surface']};
            border: 1px solid {palette['border']};
            border-radius: 22px 22px 0 0;
            padding: 10px 16px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            font-size: 0.82rem;
            font-weight: 600;
            color: {palette['text']};
            margin-bottom: 10px;
        }}
        .mobile-bottom-nav {{
            background-color: {palette['surface']};
            border: 1px solid {palette['border']};
            border-radius: 0 0 22px 22px;
            padding: 10px 8px;
            margin-top: 18px;
            display: flex;
            justify-content: space-around;
            font-size: 0.75rem;
            font-weight: 600;
            color: {palette['text_muted']};
        }}
        .mobile-nav-active {{
            color: {palette['primary']};
            font-weight: 700;
        }}

        /* Karta QR */
        .qr-card {{
            background-color: {palette['surface']};
            border: 2px solid {palette['primary']};
            border-radius: 14px;
            padding: 16px;
            text-align: center;
        }}
    </style>
    """
    st.markdown(css, unsafe_allow_html=True)


# ==============================================================================
# SŁOWNIK „PKO PROSTO” (POZIOM B2) — PEŁNE TŁUMACZENIE PL / EN / UA
# ==============================================================================
T = {
    "PL": {
        "hub_title": "Sprawy i dokumenty",
        "hub_sub": "Wszystkie Twoje sprawy w jednym miejscu. Pobierasz dane w 30 sekund lub dodajesz plik bez wychodzenia z domu.",
        "trust_bar": "Bezpieczne przesyłanie w PKO Banku Polskim — nigdy nie prosimy o dokumenty przez e-mail ani link w SMS.",
        "attention_hdr": "Wymaga Twojej uwagi",
        "attention_ok": "Wszystko gotowe. Nie masz teraz pilnych spraw do załatwienia.",
        "days_left": "Zostało {d} dni",
        "cta_add": "Dodaj dokument",
        "cta_fix": "Popraw tylko ten plik",
        "tab_active": "W toku i do załatwienia",
        "tab_new": "Wyślij dokument",
        "tab_archive": "Archiwum i e-Doręczenia",
        "filter_cat": "Obszar sprawy",
        "filter_stat": "Status",
        "all": "Wszystkie",
        "open_case": "Otwórz szczegóły",
        "save_resume": "Postęp zapisujemy automatycznie — możesz wrócić w to miejsce później na telefonie lub komputerze.",
        "zu_badge": "NAJSZYBCIEJ • OK. 30 SEKUND",
        "zu_title": "Pobierz dane automatycznie — bez skanowania",
        "zu_desc": "Nie musisz szukać papierów ani robić zdjęć. Pobierzemy potwierdzone dane bezpiecznie z zaufanego źródła.",
        "fb_title": "Wolę dodać plik lub zrobić zdjęcie",
        "reuse_title": "Masz już aktualne zaświadczenie o dochodach (ważne do 30.06.2027)",
        "reuse_desc": "Czy chcesz użyć go także w tym wniosku? Nie podpinamy dokumentów bez Twojej zgody — zapiszemy kopię wyłącznie w aktach tej sprawy.",
        "reuse_yes": "Tak, użyj ponownie",
        "reuse_no": "Dodaję nowy plik poniżej",
        "aml_note": "Prosimy o ten dokument zgodnie z ustawą AML, aby Twoje konto działało bez ograniczeń. Prześlij go wyłącznie tutaj.",
        "aml_screen_err": "W sprawach AML nie możemy przyjąć zrzutu ekranu (.png). Zapisz oryginalny plik PDF z banku lub zrób pełne zdjęcie dokumentu.",
        "qr_btn": "Zeskanuj aplikacją PKO (Push / kod QR)",
        "qr_sim": "Symuluj wykonanie skanu w telefonie",
        "share_sheet_btn": "Udostępnij PDF z telefonu (Share Sheet: e-Urząd / Poczta)",
        "ai_banner": "Rozmawiasz z Asystentem AI PKO",
        "ai_how": "Jak działa Asystent AI? (Art. 50 AI Act)",
        "ai_how_body": "Pomagam szybko znaleźć właściwy formularz i sprawdzam czytelność plików przed wysłaniem. Decyzje w Twoich sprawach zawsze podejmują pracownicy banku.",
        "ai_human_btn": "Połącz z doradcą",
        "status_labels": {
            "Wymaga działania": "Do załatwienia",
            "Do dosłania": "Do dosłania",
            "Do poprawy": "Do poprawy",
            "W weryfikacji": "Sprawdzamy",
            "Zaakceptowano": "Zaakceptowano",
            "Oczekuje": "Oczekuje",
        },
        "tracker": ["Do dosłania", "Skan bezp.", "Sprawdzamy", "Poprawka", "Gotowe"],
        "nigo_sec_msg": "Nie udało się potwierdzić tego dokumentu online. Aby przyspieszyć sprawę, pobierz dane bezpośrednio z ZUS (30 sekund) albo okaż dokument w dowolnym oddziale PKO.",
    },
    "EN": {
        "hub_title": "Cases & Documents",
        "hub_sub": "All your banking matters in one place. Verify digitally in 30 seconds or upload files securely.",
        "trust_bar": "Secure PKO Bank Polski transfer — we never ask for documents via e-mail or SMS links.",
        "attention_hdr": "Needs your attention",
        "attention_ok": "You're all set. No urgent items right now.",
        "days_left": "{d} days left",
        "cta_add": "Add document",
        "cta_fix": "Fix only this file",
        "tab_active": "In progress",
        "tab_new": "Send a document",
        "tab_archive": "Archive & e-Delivery",
        "filter_cat": "Category",
        "filter_stat": "Status",
        "all": "All",
        "open_case": "Open details",
        "save_resume": "Your progress is saved automatically — continue anytime on mobile or desktop.",
        "zu_badge": "FASTEST • ~30 SECONDS",
        "zu_title": "Fetch data automatically — no scanning",
        "zu_desc": "Skip paper forms and PDFs. We verify your data directly from a trusted digital source.",
        "fb_title": "I prefer to upload a file or photo",
        "reuse_title": "You already have a valid income certificate (valid until 30.06.2027)",
        "reuse_desc": "Would you like to reuse it for this application? We never attach files automatically — we'll save a copy only in this case file.",
        "reuse_yes": "Yes, reuse document",
        "reuse_no": "I'll upload a new file below",
        "aml_note": "We request this under AML regulations to keep your account working without restrictions. Submit it securely here only.",
        "aml_screen_err": "Screenshots (.png) cannot be accepted for AML checks. Please upload an original PDF or a full photo of the document.",
        "qr_btn": "Scan with PKO mobile app (Push / QR)",
        "qr_sim": "Simulate phone scan completion",
        "share_sheet_btn": "Share PDF from phone (Share Sheet: Tax App / Mail)",
        "ai_banner": "You are chatting with PKO AI Assistant",
        "ai_how": "How does AI work here? (EU AI Act Art. 50)",
        "ai_how_body": "I help you find the right slot and check file readability before upload. Final decisions are always made by bank specialists.",
        "ai_human_btn": "Connect with an advisor",
        "status_labels": {
            "Wymaga działania": "Action needed",
            "Do dosłania": "Upload needed",
            "Do poprawy": "Needs fix",
            "W weryfikacji": "Reviewing",
            "Zaakceptowano": "Accepted",
            "Oczekuje": "Pending",
        },
        "tracker": ["To send", "Security scan", "Reviewing", "Needs fix", "Done"],
        "nigo_sec_msg": "We could not verify this document online. To speed things up, fetch data directly from ZUS (30 seconds) or show the document at any PKO branch.",
    },
    "UA": {
        "hub_title": "Справи та документи",
        "hub_sub": "Усі ваші справи в одному місці. Отримуйте дані за 30 секунд або безпечно додавайте файли онлайн.",
        "trust_bar": "Безпечна передача у PKO Bank Polski — ми ніколи не просимо документи через e-mail або посилання в SMS.",
        "attention_hdr": "Потребує вашої уваги",
        "attention_ok": "Усе готово. Наразі немає термінових справ.",
        "days_left": "Залишилось {d} дн.",
        "cta_add": "Додати документ",
        "cta_fix": "Виправити лише цей файл",
        "tab_active": "У процесі",
        "tab_new": "Надіслати документ",
        "tab_archive": "Архів та e-Doręczenia",
        "filter_cat": "Категорія",
        "filter_stat": "Статус",
        "all": "Усі",
        "open_case": "Відкрити деталі",
        "save_resume": "Прогрес зберігається автоматично — ви можете продовжити пізніше на телефоні або комп'ютері.",
        "zu_badge": "НАЙШВИДШЕ • ~30 СЕКУНД",
        "zu_title": "Отримайте дані автоматично — без сканування",
        "zu_desc": "Не потрібно шукати папери чи робити фото. Ми безпечно завантажимо підтверджені дані з надійного джерела.",
        "fb_title": "Я краще додам файл або фото",
        "reuse_title": "У вас уже є чинна довідка про доходи (дійсна до 30.06.2027)",
        "reuse_desc": "Бажаєте використати її і в цій заявці? Ми не прикріплюємо файли автоматично — збережемо копію лише у цій справі.",
        "reuse_yes": "Так, використати повторно",
        "reuse_no": "Додам новий файл нижче",
        "aml_note": "Ми просимо цей документ відповідно до закону AML, щоб ваш рахунок працював без обмежень. Надсилайте його лише тут.",
        "aml_screen_err": "У справах AML ми не приймаємо скріншоти (.png). Завантажте оригінальний PDF або повне фото документа.",
        "qr_btn": "Сканувати додатком PKO (Push / QR-код)",
        "qr_sim": "Змоделювати сканування з телефону",
        "share_sheet_btn": "Поділитися PDF з телефону (Share Sheet)",
        "ai_banner": "Ви спілкуєтесь з AI-асистентом PKO",
        "ai_how": "Як працює AI-асистент? (Art. 50 AI Act)",
        "ai_how_body": "Я допомагаю швидко знайти потрібну форму та перевіряю якість файлів. Рішення щодо справ завжди приймають працівники банку.",
        "ai_human_btn": "З'єднати з консультантом",
        "status_labels": {
            "Wymaga działania": "Потрібна дія",
            "Do dosłania": "Потрібен файл",
            "Do poprawy": "До виправлення",
            "W weryfikacji": "Перевіряємо",
            "Zaakceptowano": "Прийнято",
            "Oczekuje": "Очікує",
        },
        "tracker": ["Подання", "Скан безпеки", "Перевірка", "Виправлення", "Готово"],
        "nigo_sec_msg": "Не вдалося підтвердити цей документ онлайн. Щоб прискорити справу, отримайте дані напряму з ZUS (30 секунд) або покажіть документ у відділенні PKO.",
    },
}

# 4-klasowa taksonomia NIGO w standardzie „PKO Prosto” (relacja 1:1 z komunikatem klienta)
NIGO_CODES = {
    "NIGO-TECH-01": {
        "group": "NIGO-TECH",
        "label": "NIGO-TECH-01 • Plik zabezpieczony hasłem",
        "title": {"PL": "Plik jest zabezpieczony hasłem", "EN": "File is password-protected", "UA": "Файл захищений паролем"},
        "msg": {
            "PL": "Nie możemy go otworzyć. Zapisz plik bez hasła i dodaj go ponownie — pozostałe dokumenty są już zaakceptowane.",
            "EN": "We can't open it. Save the file without a password and upload it again — your other files remain accepted.",
            "UA": "Ми не можемо його відкрити. Збережіть файл без пароля та додайте ще раз — інші документи вже прийнято.",
        },
        "is_sec": False,
    },
    "NIGO-TECH-02": {
        "group": "NIGO-TECH",
        "label": "NIGO-TECH-02 • Niedozwolony zrzut ekranu (AML)",
        "title": {"PL": "Potrzebujemy pełnego pliku zamiast zrzutu ekranu", "EN": "Full document required instead of screenshot", "UA": "Потрібен повний файл замість скріншота"},
        "msg": {
            "PL": "W sprawach AML nie akceptujemy zrzutów ekranu. Pobierz oryginalny PDF z banku lub zrób pełne zdjęcie strony.",
            "EN": "Screenshots aren't accepted for AML checks. Upload an original PDF or a full photo of the document.",
            "UA": "У справах AML скріншоти не приймаються. Завантажте оригінальний PDF або повне фото документа.",
        },
        "is_sec": False,
    },
    "NIGO-FORM-01": {
        "group": "NIGO-FORM",
        "label": "NIGO-FORM-01 • Brak potwierdzenia opłaty składki / ważność >30 dni",
        "title": {"PL": "Brakuje potwierdzenia opłaty lub dokument stracił ważność", "EN": "Missing payment proof or expired certificate", "UA": "Немає підтвердження оплати або документ застарів"},
        "msg": {
            "PL": "Dodaj potwierdzenie opłacenia składki albo pobierz aktualne dane z ZUS w 30 sekund. Pozostałe dokumenty są już zaakceptowane.",
            "EN": "Please add payment confirmation or fetch current data from ZUS in 30 seconds. Your other files stay accepted.",
            "UA": "Додайте підтвердження оплати або отримайте актуальні дані з ZUS за 30 секунд. Інші документи вже прийнято.",
        },
        "is_sec": False,
    },
    "NIGO-MERYT-01": {
        "group": "NIGO-MERYT",
        "label": "NIGO-MERYT-01 • Brak wpisu cesji praw na PKO BP",
        "title": {"PL": "W polisie brakuje cesji na PKO Bank Polski", "EN": "Policy lacks assignment of rights to PKO BP", "UA": "У полісі відсутня цесія на користь PKO BP"},
        "msg": {
            "PL": "Dodaj zaktualizowaną polisę z wpisem cesji na PKO Bank Polski S.A. Pozostałe 2 dokumenty są już zaakceptowane.",
            "EN": "Please attach the updated policy with assignment to PKO Bank Polski S.A. Your other 2 documents remain accepted.",
            "UA": "Додайте оновлений поліс із цесією на PKO Bank Polski S.A. Інші 2 документи вже прийнято.",
        },
        "is_sec": False,
    },
    "NIGO-SEC-01": {
        "group": "NIGO-SEC",
        "label": "NIGO-SEC-01 • Anomalia integralności pliku (Anti-Fraud)",
        "title": {"PL": "Nie udało się potwierdzić tego dokumentu online", "EN": "Could not verify document online", "UA": "Не вдалося підтвердити документ онлайн"},
        "msg": {
            "PL": T["PL"]["nigo_sec_msg"],
            "EN": T["EN"]["nigo_sec_msg"],
            "UA": T["UA"]["nigo_sec_msg"],
        },
        "is_sec": True,
    },
}


# ==============================================================================
# DANE SYNTETYCZNE (SPRAWY, POKÓJ HIPOTECZNY, ARCHIWUM, ŚLAD AUDYTOWY)
# ==============================================================================
def get_initial_cases():
    today = date.today()
    return [
        {
            "id": "SPR-2027-1042",
            "category": "AML / KYC",
            "title": {
                "PL": "Potwierdź źródło wpłaty do 20 maja",
                "EN": "Confirm source of funds by May 20",
                "UA": "Підтвердіть джерело коштів до 20 травня",
            },
            "short_reason": {
                "PL": "Prosimy o to zgodnie z ustawą AML, aby Twoje konto działało bez ograniczeń.",
                "EN": "Requested under AML law so your account keeps working without limits.",
                "UA": "Просимо згідно із законом AML, щоб ваш рахунок працював без обмежень.",
            },
            "eta_text": {
                "PL": "Zwykle sprawdzamy dokument w ciągu 4 godzin roboczych",
                "EN": "We usually verify within 4 business hours",
                "UA": "Зазвичай перевіряємо протягом 4 робочих годин",
            },
            "status": "Wymaga działania",
            "days_left": 5,
            "required_slot": "Umowa sprzedaży lub potwierdzenie źródła środków (PDF)",
            "accepted_docs": ["Ankieta aktualizacji danych KYC (zatwierdzona)"],
            "uploaded_file": None,
            "channel": "Oczekuje na klienta",
            "nigo_code": None,
            "internal_flag": None,
            "zero_upload_label": {
                "PL": "Potwierdź tożsamość przez mObywatel / EUDI Wallet",
                "EN": "Verify identity via mObywatel / EUDI Wallet",
                "UA": "Підтвердити особу через mObywatel / EUDI Wallet",
            },
            "reuse_available": False,
            "reuse_used": False,
            "is_insurance_rodo9": False,
            "requires_maker_checker": True,
            "maker_checked": False,
            "ai_confidence": 94,
            "ai_exception_field": None,
            "forensics_status": "Oczekuje na plik",
            "updated_at": str(today - timedelta(days=1)),
        },
        {
            "id": "SPR-2027-0987",
            "category": "Kredyt hipoteczny",
            "title": {
                "PL": "Doślij polisę mieszkania, aby uruchomić kredyt",
                "EN": "Add property insurance to disburse your mortgage",
                "UA": "Додайте поліс житла для виплати іпотеки",
            },
            "short_reason": {
                "PL": "Dwa z trzech dokumentów są już gotowe. Brakuje tylko wpisu cesji na PKO BP.",
                "EN": "2 of 3 documents are already accepted. Only the assignment clause is missing.",
                "UA": "2 з 3 документів уже прийнято. Не вистачає лише запису про цесію на PKO BP.",
            },
            "eta_text": {
                "PL": "Po dosłaniu sprawdzimy polisę jeszcze dziś do 16:00",
                "EN": "Once uploaded, we'll verify today by 4:00 PM",
                "UA": "Після подачі перевіримо сьогодні до 16:00",
            },
            "status": "Do poprawy",
            "days_left": 3,
            "required_slot": "Polisa nieruchomości z cesją praw na PKO BP",
            "accepted_docs": [
                "Wniosek o wpis hipoteki",
                "Potwierdzenie opłaty sądowej KW",
            ],
            "uploaded_file": "polisa_dom_2027.pdf",
            "channel": "Serwis internetowy PKO",
            "nigo_code": "NIGO-MERYT-01",
            "internal_flag": None,
            "zero_upload_label": {
                "PL": "Pobierz dane dochodowe przez ZUS UDK / Otwartą Bankowość",
                "EN": "Fetch income via ZUS API / Open Banking",
                "UA": "Отримати дохід через ZUS API / Open Banking",
            },
            "reuse_available": True,
            "reuse_used": False,
            "is_insurance_rodo9": False,
            "requires_maker_checker": False,
            "maker_checked": False,
            "ai_confidence": 68,
            "ai_exception_field": "Kwota składki na str. 2 (1 450 zł) — brak potwierdzenia opłaty i wpisu cesji",
            "forensics_status": "Clear (brak oznak ingerencji AI)",
            "updated_at": str(today),
        },
        {
            "id": "SPR-2027-1105",
            "category": "Reklamacje",
            "title": {
                "PL": "Sprawdzamy Twoją reklamację płatności kartą",
                "EN": "We're reviewing your card payment dispute",
                "UA": "Перевіряємо вашу рекламацію оплати карткою",
            },
            "short_reason": {
                "PL": "Otrzymaliśmy wszystkie materiały. Odpowiemy najpóźniej w ciągu 11 dni roboczych.",
                "EN": "We have all your evidence. You'll get a response within 11 business days.",
                "UA": "Ми отримали всі матеріали. Відповімо протягом 11 робочих днів.",
            },
            "eta_text": {
                "PL": "Dzień 4 z 15 dni roboczych (termin ustawowy)",
                "EN": "Day 4 of 15 business days (statutory SLA)",
                "UA": "День 4 із 15 робочих днів (законний термін)",
            },
            "status": "W weryfikacji",
            "days_left": 11,
            "required_slot": "Potwierdzenie rezygnacji z subskrypcji",
            "accepted_docs": ["Dane transakcji z historii PKO (dodane automatycznie)"],
            "uploaded_file": "rezygnacja_subskrypcja_potwierdzenie.png",
            "channel": "Aplikacja mobilna PKO",
            "nigo_code": None,
            "internal_flag": None,
            "zero_upload_label": None,
            "reuse_available": False,
            "reuse_used": False,
            "is_insurance_rodo9": False,
            "requires_maker_checker": False,
            "maker_checked": False,
            "ai_confidence": 96,
            "ai_exception_field": None,
            "forensics_status": "Clear (zrzut ekranu dozwolony w reklamacji)",
            "updated_at": str(today - timedelta(days=4)),
        },
        {
            "id": "SPR-2027-1120",
            "category": "Ubezpieczenia",
            "title": {
                "PL": "Dodaj dokumenty ze zdarzenia do polisy NNW",
                "EN": "Add medical documents for your NNW insurance claim",
                "UA": "Додайте документи за страховим випадком NNW",
            },
            "short_reason": {
                "PL": "Numer polisy i rachunek do wypłaty uzupełniliśmy automatycznie.",
                "EN": "Policy number and payout account were auto-filled.",
                "UA": "Номер полісу та рахунок для виплати заповнено автоматично.",
            },
            "eta_text": {
                "PL": "Dokumenty trafiają szyfrowanym kanałem wprost do PKO Ubezpieczenia",
                "EN": "Encrypted pass-through directly to PKO Insurance",
                "UA": "Зашифрований канал напряму до PKO Ubezpieczenia",
            },
            "status": "Do dosłania",
            "days_left": 14,
            "required_slot": "Dokumentacja medyczna ze zdarzenia (PDF / JPG)",
            "accepted_docs": ["Numer polisy PKO i rachunek do wypłaty (auto-fill)"],
            "uploaded_file": None,
            "channel": "Oczekuje na klienta",
            "nigo_code": None,
            "internal_flag": None,
            "zero_upload_label": None,
            "reuse_available": False,
            "reuse_used": False,
            "is_insurance_rodo9": True,
            "requires_maker_checker": False,
            "maker_checked": False,
            "ai_confidence": 92,
            "ai_exception_field": None,
            "forensics_status": "Izolacja PKO TU S.A. (osobny klucz KMS)",
            "updated_at": str(today - timedelta(days=2)),
        },
    ]


def get_initial_archive():
    today = date.today()
    return [
        {
            "ID sprawy": "SPR-2027-0811",
            "Dokument": "Zaświadczenie o dochodach (ZUS UDK)",
            "Obszar": "Kredyt hipoteczny",
            "Data wpływu": str(today - timedelta(days=12)),
            "Źródło": "Zero-Upload (ZUS API)",
            "Ważny do": "2027-06-30",
            "Nośnik": "Trwały Nośnik KIR",
        },
        {
            "ID sprawy": "SPR-2027-0794",
            "Dokument": "Ankieta okresowa AML / KYC",
            "Obszar": "AML / KYC",
            "Data wpływu": str(today - timedelta(days=25)),
            "Źródło": "Aplikacja mobilna PKO",
            "Ważny do": str(today + timedelta(days=340)),
            "Nośnik": "Trwały Nośnik KIR",
        },
        {
            "ID sprawy": "SPR-2027-0640",
            "Dokument": "Odpowiedź na reklamację – zwrot opłaty",
            "Obszar": "Reklamacje",
            "Data wpływu": str(today - timedelta(days=48)),
            "Źródło": "Serwis internetowy PKO",
            "Ważny do": "Bezterminowo",
            "Nośnik": "e-Doręczenia (Q-Doręczenie)",
        },
    ]


def get_initial_mortgage_room():
    today = date.today()
    return {
        "app_id": "HIP-KEF-2027-8841",
        "property_desc": "Cyfrowy Kredyt Hipoteczny (Modelowa Umowa KEF) • Mieszkanie 620 000 zł",
        "kw_number": "RZ1Z/00148291/4",
        "broker_days_left": 11,
        "shared_docs": [
            {
                "key": "umowa",
                "name": "Umowa przedwstępna sprzedaży mieszkania",
                "status": "Zaakceptowano",
                "method": "PDF • Document Forensics: Clear",
                "zero_upload_label": None,
                "uploaded_by": "Marek Wiśniewski (Pośrednik)",
            },
            {
                "key": "ekw",
                "name": "Odpis z Elektronicznej Księgi Wieczystej (EKW)",
                "status": "Oczekuje",
                "method": None,
                "zero_upload_label": "Pobierz automatycznie z EKW (RZ1Z/00148291/4)",
                "uploaded_by": None,
            },
            {
                "key": "polisa",
                "name": "Ubezpieczenie nieruchomości z cesją na PKO BP",
                "status": "Oczekuje",
                "method": None,
                "zero_upload_label": "Podłącz polisę PKO Dom (bez wgrywania PDF)",
                "uploaded_by": None,
            },
        ],
        "borrowers": {
            "jan": {
                "name": "Jan Kowalski",
                "role_label": "Główny wnioskodawca (klient PKO BP)",
                "auth_badge": "Zalogowany w PKO Banku Polskim",
                "status": "Oczekuje",
                "income_summary": "Umowa o pracę • wpływy na konto w PKO BP",
                "private_amount": "11 850 zł netto / mies. (widoczne tylko dla Ciebie)",
                "method": None,
                "valid_until": None,
                "zero_upload_label": "Potwierdź dochód z własnych wpływów w PKO (30 s)",
                "signed": False,
                "signed_at": None,
            },
            "anna": {
                "name": "Anna Nowak",
                "role_label": "Współkredytobiorca (gość spoza banku)",
                "auth_badge": "Dostęp gościnny: mObywatel / EUDI Wallet",
                "status": "Oczekuje",
                "income_summary": "Umowa o pracę • konto w innym banku + BIK",
                "private_amount": "9 420 zł netto / mies. (widoczne tylko dla Ciebie)",
                "method": None,
                "valid_until": str(today + timedelta(days=5)),
                "zero_upload_label": "Pobierz dochód przez ZUS UDK / Otwartą Bankowość (30 s)",
                "signed": False,
                "signed_at": None,
            },
        },
    }


def get_initial_audit_log():
    now_str = datetime.now().strftime("%Y-%m-%d %H:%M")
    return [
        {
            "Czas": now_str,
            "Sprawa": "SPR-2027-0987",
            "Aktor": "Suwerenny Agent AI (v2.4)",
            "Zdarzenie": "Odczyt IDP polisy — 6/7 pól zgodnych, 1 wyjątek (pewność 68%), Forensics: Clear",
        },
        {
            "Czas": now_str,
            "Sprawa": "SPR-2027-1105",
            "Aktor": "System Zero-Trust (OChK)",
            "Zdarzenie": "Skan AV + Deep CDR OK; podpięto automatycznie metadane transakcji z historii PKO",
        },
    ]


def init_state():
    defaults = {
        "cases": get_initial_cases(),
        "archive": get_initial_archive(),
        "mortgage_room": get_initial_mortgage_room(),
        "audit_log": get_initial_audit_log(),
        "selected_case_id": "SPR-2027-1042",
        "qr_open_for": None,
        "dark_mode": False,
        "simple_mode": False,
        "group_kyc_synced": False,
        "ai_stale_summary": False,
        "roi_vol": 100000,
        "roi_avg_min": 15,
        "roi_nigo_rate": 28,
        "roi_nigo_min": 10,
        "roi_nigo_red": 60,
        "roi_auto_rate": 45,
        "roi_fte_cost": 135000,
        "roi_capex": 22.0,
        "roi_opex": 5.5,
    }
    for k, v in defaults.items():
        if k not in st.session_state:
            st.session_state[k] = v


def reset_demo():
    st.session_state.cases = get_initial_cases()
    st.session_state.archive = get_initial_archive()
    st.session_state.mortgage_room = get_initial_mortgage_room()
    st.session_state.audit_log = get_initial_audit_log()
    st.session_state.selected_case_id = "SPR-2027-1042"
    st.session_state.qr_open_for = None
    st.session_state.group_kyc_synced = False
    st.session_state.ai_stale_summary = False


def log_audit(case_id: str, actor: str, event: str):
    st.session_state.audit_log.insert(
        0,
        {
            "Czas": datetime.now().strftime("%Y-%m-%d %H:%M:%S"),
            "Sprawa": case_id,
            "Aktor": actor,
            "Zdarzenie": event,
        },
    )


def apply_preset_mvp():
    st.session_state.roi_vol = 50000
    st.session_state.roi_avg_min = 12
    st.session_state.roi_nigo_rate = 28
    st.session_state.roi_nigo_min = 10
    st.session_state.roi_nigo_red = 55
    st.session_state.roi_auto_rate = 40
    st.session_state.roi_fte_cost = 135000
    st.session_state.roi_capex = 6.0
    st.session_state.roi_opex = 1.5


def apply_preset_full():
    st.session_state.roi_vol = 100000
    st.session_state.roi_avg_min = 15
    st.session_state.roi_nigo_rate = 28
    st.session_state.roi_nigo_min = 10
    st.session_state.roi_nigo_red = 60
    st.session_state.roi_auto_rate = 45
    st.session_state.roi_fte_cost = 135000
    st.session_state.roi_capex = 22.0
    st.session_state.roi_opex = 5.5


init_state()


# ==============================================================================
# KOMPONENTY POMOCNICZE UI
# ==============================================================================
def get_pill_html(status: str, lang: str = "PL") -> str:
    label = T[lang]["status_labels"].get(status, status)
    if status in ("Wymaga działania", "Do dosłania", "Oczekuje"):
        return f'<span class="pill pill-urgent">● {label}</span>'
    if status == "Do poprawy":
        return f'<span class="pill pill-fix">▲ {label}</span>'
    if status == "W weryfikacji":
        return f'<span class="pill pill-review">◷ {label}</span>'
    return f'<span class="pill pill-done">✓ {label}</span>'


def render_wise_tracker(status: str, lang: str):
    steps = T[lang]["tracker"]
    idx_map = {
        "Wymaga działania": 0,
        "Do dosłania": 0,
        "W weryfikacji": 2,
        "Do poprawy": 3,
        "Zaakceptowano": 4,
    }
    curr = idx_map.get(status, 0)
    parts = ['<div class="wise-tracker">']
    for i, name in enumerate(steps):
        if status == "Zaakceptowano":
            cls = "wise-step wise-done"
            prefix = "✓ "
        elif status == "Do poprawy" and i == 3:
            cls = "wise-step wise-warn"
            prefix = "▲ "
        elif i < curr:
            cls = "wise-step wise-done"
            prefix = "✓ "
        elif i == curr:
            cls = "wise-step wise-active"
            prefix = "● "
        else:
            cls = "wise-step"
            prefix = ""
        parts.append(f'<div class="{cls}">{prefix}{name}</div>')
    parts.append("</div>")
    st.markdown("".join(parts), unsafe_allow_html=True)


def add_to_archive(case_obj: dict, doc_name: str, source_label: str, medium: str = "Trwały Nośnik KIR"):
    today = date.today()
    st.session_state.archive.insert(
        0,
        {
            "ID sprawy": case_obj["id"],
            "Dokument": doc_name,
            "Obszar": case_obj["category"],
            "Data wpływu": str(today),
            "Źródło": source_label,
            "Ważny do": str(today + timedelta(days=365)),
            "Nośnik": medium,
        },
    )


def find_case(case_id: str):
    for c in st.session_state.cases:
        if c["id"] == case_id:
            return c
    return st.session_state.cases[0]


def run_security_pipeline(doc_label: str, is_signed: bool = False):
    """Krokowy potok Zero-Trust i Document Intelligence zamiast ogólnego spinnera."""
    with st.status("Sprawdzamy Twój dokument...", expanded=True) as status_box:
        st.write("1. Weryfikacja formatu i sygnatury binarnej (magic bytes)...")
        time.sleep(0.28)
        if is_signed:
            st.write("2. Weryfikacja kwalifikowanego podpisu mSzafir / pieczęci KAS ✓ (zapis WORM bez naruszania podpisu)")
        else:
            st.write("2. Skan antywirusowy i oczyszczanie Deep CDR (ochrona zero-day) ✓")
        time.sleep(0.32)
        st.write("3. Kontrola czytelności i spójności (Document Forensics + Suwerenny Agent AI) ✓")
        time.sleep(0.28)
        status_box.update(label=f"Gotowe — plik „{doc_label}” bezpiecznie zapisany", state="complete", expanded=False)


# ==============================================================================
# PANEL STEROWANIA PREZENTACJĄ (SIDEBAR)
# ==============================================================================
with st.sidebar:
    st.markdown(
        '<div class="pko-logo" style="margin-bottom:4px;">PKO<span class="pko-dot"></span>'
        '<span class="pko-logo-sub">Bank Polski</span></div>',
        unsafe_allow_html=True,
    )
    st.caption("Zunifikowane Centrum Spraw i Dokumentów • 2027")
    st.divider()

    mode = st.radio(
        "Perspektywa prezentacji:",
        [
            "📱 Klient – Aplikacja mobilna PKO",
            "💻 Klient – Serwis internetowy PKO",
            "🏠 Pokój Hipoteki KEF (Współkredytobiorcy)",
            "🛡️ Kokpit Pracownika 360° (AI + CRM)",
            "📊 Kalkulator ROI (Zarząd / CFO)",
        ],
    )

    st.divider()
    lang = st.radio("Język interfejsu klienta:", ["PL", "EN", "UA"], horizontal=True)

    col_t1, col_t2 = st.columns(2)
    with col_t1:
        st.session_state.dark_mode = st.toggle("Tryb ciemny", value=st.session_state.dark_mode)
    with col_t2:
        st.session_state.simple_mode = st.toggle("Tryb prosty", value=st.session_state.simple_mode)

    st.caption("Tryb ciemny nawiązuje do v. 3.190 (WCAG 2.2 AA/AAA). Tryb prosty zwiększa czytelność (PAD / B2+).")
    st.divider()
    st.button("🔄 Resetuj scenariusz demo", on_click=reset_demo, use_container_width=True)

# Wstrzykujemy wybrane tokeny kolorystyczne po odczytaniu przełączników
inject_theme_css(st.session_state.dark_mode, st.session_state.simple_mode)


# ==============================================================================
# 1. WIDOK KLIENTA (APLIKACJA MOBILNA PKO / SERWIS INTERNETOWY PKO)
# ==============================================================================
def render_client_view(is_mobile: bool):
    t = T[lang]

    if is_mobile:
        _, root_col, _ = st.columns([0.95, 1.55, 0.95])
    else:
        root_col = st.container()

    with root_col:
        # Górna belka kanału (autentyczna dla 2026/2027)
        if is_mobile:
            st.markdown(
                """
                <div class="mobile-shell-top">
                    <span>12:30</span>
                    <span class="pko-logo" style="font-size:0.95rem;">PKO<span class="pko-dot" style="width:8px;height:8px;margin-bottom:-4px;"></span></span>
                    <span>5G • 94%</span>
                </div>
                """,
                unsafe_allow_html=True,
            )
        else:
            st.markdown(
                """
                <div class="pko-topbar">
                    <div class="pko-logo">PKO<span class="pko-dot"></span><span class="pko-logo-sub">Bank Polski</span></div>
                    <div class="pko-nav-links">
                        <span>Start</span>
                        <span>Płatności</span>
                        <span>Moje produkty</span>
                        <span class="pko-nav-active">Sprawy i dokumenty</span>
                        <span>Oferta</span>
                    </div>
                    <div style="font-size:0.84rem;opacity:0.8;">🔍 Szukaj &nbsp;|&nbsp; 👤 Jan K.</div>
                </div>
                """,
                unsafe_allow_html=True,
            )

        # Nagłówek Hubu
        st.markdown(
            f"""
            <div class="hub-hero">
                <h2>{t['hub_title']}</h2>
                <p>{t['hub_sub']}</p>
            </div>
            <div class="trust-bar">🛡️ {t['trust_bar']}</div>
            """,
            unsafe_allow_html=True,
        )

        # ----------------------------------------------------------------------
        # PROAKTYWNA KARTA NA PULPICIE: "WYMAGA TWOJEJ UWAGI"
        # ----------------------------------------------------------------------
        urgent_cases = [
            c for c in st.session_state.cases
            if c["status"] in ("Wymaga działania", "Do poprawy", "Do dosłania")
        ]

        if urgent_cases:
            top_case = urgent_cases[0]
            st.markdown(
                f"""
                <div class="attention-card">
                    <div class="attention-hdr">
                        <span>⚠️ {t['attention_hdr']} ({len(urgent_cases)})</span>
                        <span class="pill pill-urgent">⏳ {t['days_left'].format(d=top_case['days_left'])}</span>
                    </div>
                    <div style="font-size:1.05rem;font-weight:700;margin-top:4px;">{top_case['title'][lang]}</div>
                    <div style="font-size:0.9rem;margin-top:4px;opacity:0.9;">{top_case['short_reason'][lang]}</div>
                </div>
                """,
                unsafe_allow_html=True,
            )
            cta_col1, cta_col2 = st.columns([1.4, 1.6]) if not is_mobile else (st.container(), st.container())
            with cta_col1:
                cta_lbl = t["cta_fix"] if top_case["status"] == "Do poprawy" else t["cta_add"]
                if st.button(f"{cta_lbl} →", key=f"hero_cta_{top_case['id']}_{is_mobile}", type="primary", use_container_width=True):
                    st.session_state.selected_case_id = top_case["id"]
                    st.rerun()
            with cta_col2:
                if len(urgent_cases) > 1:
                    second_case = urgent_cases[1]
                    if st.button(
                        f"Następna pilna: {second_case['category']} ({second_case['days_left']} dni)",
                        key=f"hero_cta2_{second_case['id']}_{is_mobile}",
                        use_container_width=True,
                    ):
                        st.session_state.selected_case_id = second_case["id"]
                        st.rerun()
        else:
            st.success(f"✓ {t['attention_ok']}")

        # ----------------------------------------------------------------------
        # 3 ZAKŁADKI CENTRALNEGO HUBU
        # ----------------------------------------------------------------------
        tab1, tab2, tab3 = st.tabs([t["tab_active"], t["tab_new"], t["tab_archive"]])

        # === ZAKŁADKA 1: W TOKU I DO ZAŁATWIENIA ===
        with tab1:
            cats = [t["all"]] + sorted(list({c["category"] for c in st.session_state.cases}))
            stats = [t["all"], "Wymaga działania", "Do dosłania", "Do poprawy", "W weryfikacji", "Zaakceptowano"]

            if is_mobile:
                f_cat = st.selectbox(t["filter_cat"], cats, key="f_cat_m")
                f_stat = st.selectbox(t["filter_stat"], stats, key="f_stat_m")
            else:
                fc1, fc2 = st.columns(2)
                with fc1:
                    f_cat = st.selectbox(t["filter_cat"], cats, key="f_cat_w")
                with fc2:
                    f_stat = st.selectbox(t["filter_stat"], stats, key="f_stat_w")

            filtered = [
                c for c in st.session_state.cases
                if (f_cat == t["all"] or c["category"] == f_cat)
                and (f_stat == t["all"] or c["status"] == f_stat)
            ]

            for c in filtered:
                is_sel = c["id"] == st.session_state.selected_case_id
                sel_cls = "pko-card pko-card-selected" if is_sel else "pko-card"
                st.markdown(
                    f"""
                    <div class="{sel_cls}">
                        <div style="display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:6px;">
                            <span style="font-size:0.82rem;font-weight:700;opacity:0.8;">{c['category']} • {c['id']}</span>
                            {get_pill_html(c['status'], lang)}
                        </div>
                        <div style="font-size:1.05rem;font-weight:700;margin-top:6px;">{c['title'][lang]}</div>
                        <div style="font-size:0.86rem;opacity:0.82;margin-top:3px;">{c['eta_text'][lang]}</div>
                    </div>
                    """,
                    unsafe_allow_html=True,
                )
                render_wise_tracker(c["status"], lang)
                if st.button(
                    f"{'📂 Wybrana sprawa' if is_sel else '👉 ' + t['open_case']} ({c['id']})",
                    key=f"pick_{c['id']}_{is_mobile}",
                    use_container_width=True,
                ):
                    st.session_state.selected_case_id = c["id"]
                    st.rerun()

            st.divider()

            # ------------------------------------------------------------------
            # PANEL AKCJI WYBRANEJ SPRAWY (PROGRESYWNE UJAWNIANIE)
            # ------------------------------------------------------------------
            sel = find_case(st.session_state.selected_case_id)
            st.markdown(f"### {sel['title'][lang]}")
            st.markdown(
                f"{get_pill_html(sel['status'], lang)} &nbsp; <span style='font-size:0.86rem;opacity:0.8;'>{sel['eta_text'][lang]}</span>",
                unsafe_allow_html=True,
            )
            st.caption(f"💾 {t['save_resume']}")

            # Komunikat AML (prosty język + powód w 1 zdaniu)
            if sel["category"] == "AML / KYC":
                st.info(f"🛡️ {t['aml_note']}")

            # Ramka art. 9 RODO dla PKO Ubezpieczenia
            if sel["is_insurance_rodo9"]:
                st.markdown(
                    """
                    <div class="shield-box">
                        🔒 <strong>Twoje dokumenty medyczne są szczególnie chronione (art. 9 RODO)</strong><br/>
                        Administratorem danych jest <strong>PKO Towarzystwo Ubezpieczeń S.A.</strong>
                        Pliki przesyłamy szyfrowanym tunelem bezpośrednio do zespołu likwidacji szkód — doradcy bankowi nie mają do nich dostępu.
                    </div>
                    """,
                    unsafe_allow_html=True,
                )

            # Zaakceptowane wcześniej dokumenty (nigdy nie każemy wgrywać ich ponownie)
            if sel["accepted_docs"]:
                st.markdown("**Już zaakceptowane (nie musisz dodawać ich ponownie):**")
                for doc in sel["accepted_docs"]:
                    st.markdown(f"- ✅ {doc}")

            # Precyzyjny komunikat NIGO przy zwrocie "Do poprawy"
            if sel["status"] == "Do poprawy" and sel["nigo_code"]:
                nc = NIGO_CODES[sel["nigo_code"]]
                if nc["is_sec"]:
                    st.warning(f"**{nc['title'][lang]}**  \n{nc['msg'][lang]}")
                else:
                    st.error(f"**{nc['title'][lang]}**  \n{nc['msg'][lang]}")

            if sel["status"] == "Zaakceptowano":
                st.success("✅ Wszystko gotowe. Twój dokument został zaakceptowany i zapisany w Archiwum.")
            else:
                # 1. ŚCIEŻKA GŁÓWNA: ZERO-UPLOAD FIRST
                if sel["zero_upload_label"]:
                    st.markdown(
                        f"""
                        <div class="zero-upload-card">
                            <span class="pill pill-ai">⚡ {t['zu_badge']}</span>
                            <div style="font-size:1.03rem;font-weight:700;margin-top:8px;">{t['zu_title']}</div>
                            <div style="font-size:0.88rem;opacity:0.88;margin-top:3px;">{t['zu_desc']}</div>
                        </div>
                        """,
                        unsafe_allow_html=True,
                    )
                    if st.button(
                        f"⚡ {sel['zero_upload_label'][lang]}",
                        key=f"zu_{sel['id']}_{is_mobile}",
                        type="primary",
                        use_container_width=True,
                    ):
                        run_security_pipeline(sel["zero_upload_label"][lang], is_signed=True)
                        sel["status"] = "Zaakceptowano"
                        sel["nigo_code"] = None
                        sel["internal_flag"] = None
                        sel["uploaded_file"] = f"Dane cyfrowe: {sel['zero_upload_label']['PL']}"
                        sel["channel"] = "Zero-Upload (API / eID)"
                        sel["forensics_status"] = "Źródło zaufane (Zero-Upload)"
                        sel["accepted_docs"].append(f"{sel['required_slot']} — pobrano automatycznie")
                        add_to_archive(sel, f"{sel['required_slot']} (Zero-Upload)", "Zero-Upload API / eID")
                        log_audit(sel["id"], "Klient (Zero-Upload)", f"Pobrano zweryfikowane dane: {sel['zero_upload_label']['PL']}")
                        st.rerun()

                # 2. BRAMKA JAWNEJ ZGODY: DOCUMENT REUSE (WYROK WSA / PUODO)
                if sel["reuse_available"] and not sel["reuse_used"]:
                    with st.container(border=True):
                        st.markdown(f"**📄 {t['reuse_title']}**")
                        st.write(t["reuse_desc"])
                        rc1, rc2 = st.columns(2)
                        with rc1:
                            if st.button(f"✓ {t['reuse_yes']}", key=f"reuse_yes_{sel['id']}_{is_mobile}", type="primary", use_container_width=True):
                                sel["reuse_used"] = True
                                sel["accepted_docs"].append("Zaświadczenie o dochodach (dołączone za Twoją jawną zgodą)")
                                log_audit(sel["id"], "Klient (Zgoda RODO)", "Wyrażono jawną zgodę na ponowne użycie dokumentu (nowy cel i retencja)")
                                st.success("Zapisaliśmy Twoją zgodę i dołączyliśmy zaświadczenie do tej sprawy.")
                                st.rerun()
                        with rc2:
                            st.caption(t["reuse_no"])

                # 3. ŚCIEŻKA REZERWOWA: WGRAJ PLIK + SHARE SHEET / QR HANDOFF
                with st.container(border=True):
                    st.markdown(f"**📎 {t['fb_title']}**")
                    st.caption(f"Wymagany slot: {sel['required_slot']}")

                    uploaded = st.file_uploader(
                        "Wybierz plik (PDF, JPG, PNG)",
                        type=["pdf", "jpg", "jpeg", "png"],
                        key=f"up_{sel['id']}_{is_mobile}",
                    )
                    if uploaded is not None:
                        fname_l = uploaded.name.lower()
                        blocked_aml = sel["category"] == "AML / KYC" and (
                            "screen" in fname_l or "zrzut" in fname_l or fname_l.endswith(".png")
                        )
                        if blocked_aml:
                            st.error(f"⛔ {t['aml_screen_err']}")
                        else:
                            if st.button("Wyślij plik bezpiecznie →", key=f"send_{sel['id']}_{is_mobile}", type="primary", use_container_width=True):
                                run_security_pipeline(uploaded.name, is_signed=fname_l.endswith(".pdf"))
                                sel["uploaded_file"] = uploaded.name
                                sel["status"] = "W weryfikacji"
                                sel["nigo_code"] = None
                                sel["internal_flag"] = None
                                sel["channel"] = "Aplikacja mobilna PKO" if is_mobile else "Serwis internetowy PKO"
                                sel["forensics_status"] = "Clear (brak oznak ingerencji AI)"
                                sel["updated_at"] = str(date.today())
                                st.session_state.ai_stale_summary = True
                                log_audit(sel["id"], f"Klient ({sel['channel']})", f"Wgrano plik {uploaded.name}; AV + CDR OK")
                                st.rerun()

                    # Aplikacja mobilna: symulacja OS Share Sheet (iOS / Android)
                    if is_mobile:
                        st.markdown("---")
                        if st.button(f"📲 {t['share_sheet_btn']}", key=f"share_{sel['id']}", use_container_width=True):
                            run_security_pipeline("zaswiadczenie_e_urzad_skarbowy.pdf", is_signed=True)
                            sel["uploaded_file"] = "zaswiadczenie_e_urzad_skarbowy.pdf"
                            sel["status"] = "W weryfikacji"
                            sel["nigo_code"] = None
                            sel["channel"] = "Aplikacja mobilna PKO (Share Sheet)"
                            sel["forensics_status"] = "Podpis pieczęcią KAS: ważny ✓"
                            sel["updated_at"] = str(date.today())
                            log_audit(sel["id"], "Klient (Share Sheet)", "Udostępniono plik z e-Urzędu Skarbowego prosto do aplikacji PKO")
                            st.rerun()

                    # Serwis WWW: Desktop -> Mobile Push/QR Handoff (60 s token bez danych osobowych)
                    else:
                        st.markdown("---")
                        if st.button(f"📱 {t['qr_btn']}", key=f"qr_btn_{sel['id']}", use_container_width=True):
                            st.session_state.qr_open_for = None if st.session_state.qr_open_for == sel["id"] else sel["id"]

                        if st.session_state.qr_open_for == sel["id"]:
                            st.markdown(
                                """
                                <div class="qr-card">
                                    <strong>Zeskanuj kod w aplikacji mobilnej PKO (ważny 60 sekund)</strong><br/>
                                    <pre style="font-size:0.7rem;line-height:1.08;margin:10px auto;display:inline-block;">
██████████████  ██  ██  ██████████████
██          ██    ████  ██          ██
██  ██████  ██  ██  ██  ██  ██████  ██
██  ██████  ██  ████    ██  ██████  ██
██          ██  ██  ██  ██          ██
██████████████  ██  ██  ██████████████
                                    </pre><br/>
                                    <span style="font-size:0.84rem;">Jednorazowy token: <code>PKO-QR-8841-SAFE</code> (bez danych osobowych)</span><br/>
                                    <span style="font-size:0.8rem;opacity:0.8;">Wysłaliśmy także powiadomienie Push na Twój telefon.</span>
                                </div>
                                """,
                                unsafe_allow_html=True,
                            )
                            if st.button(f"📸 {t['qr_sim']}", key=f"qr_sim_{sel['id']}", type="primary", use_container_width=True):
                                with st.status("Odbieramy skan z aplikacji mobilnej PKO...", expanded=True) as sbox:
                                    st.write("📱 Smart Capture: automatyczne kadrowanie i prostowanie strony ✓")
                                    time.sleep(0.28)
                                    st.write("☀️ Kontrola jakości: brak odblasków i rozmycia, scalono w dostępny PDF ✓")
                                    time.sleep(0.28)
                                    st.write("🔒 Przesłano szyfrowanym kanałem WebSocket/TLS do przeglądarki ✓")
                                    time.sleep(0.22)
                                    sbox.update(label="Skan z telefonu gotowy i przekazany do weryfikacji", state="complete", expanded=False)
                                sel["uploaded_file"] = f"skan_smart_capture_{sel['id']}.pdf"
                                sel["status"] = "W weryfikacji"
                                sel["nigo_code"] = None
                                sel["channel"] = "Serwis WWW ↔ Aplikacja PKO (QR/Push)"
                                sel["forensics_status"] = "Clear (Smart Capture SDK)"
                                sel["updated_at"] = str(date.today())
                                st.session_state.qr_open_for = None
                                log_audit(sel["id"], "Klient (QR Handoff)", "Wykonano skan w aplikacji mobilnej PKO i zsynchronizowano z WWW")
                                st.rerun()

        # === ZAKŁADKA 2: WYŚLIJ DOKUMENT + ASYSTENT AI (ART. 50 AI ACT) ===
        with tab2:
            # Warstwa 1: stałe, widoczne przed pierwszą interakcją ujawnienie AI (Art. 50 AI Act)
            st.markdown(f'<div class="ai-disclosure">✨ {t["ai_banner"]}</div>', unsafe_allow_html=True)
            # Warstwa 2: rozwijane wyjaśnienie + przycisk kontaktu z człowiekiem
            with st.expander(f"ℹ️ {t['ai_how']}"):
                st.write(t["ai_how_body"])
                if st.button(f"👤 {t['ai_human_btn']}", key=f"human_{is_mobile}"):
                    st.info("Połączenie z doradcą PKO Banku Polskiego — średni czas oczekiwania: poniżej 1 minuty.")

            intent = st.text_input(
                "Napisz własnymi słowami, co chcesz załatwić:",
                placeholder="np. chcę wysłać odnowioną polisę mieszkania albo faktury KSeF...",
                key=f"intent_txt_{is_mobile}",
            )

            suggested = "Kredyt hipoteczny"
            if intent:
                ql = intent.lower()
                if any(w in ql for w in ["aml", "dowód", "wpłat", "środk", "sof"]):
                    suggested = "AML / KYC"
                elif any(w in ql for w in ["reklam", "kart", "oszust", "chargeback"]):
                    suggested = "Reklamacje"
                elif any(w in ql for w in ["szkod", "ubezpiecz", "nnw", "lekarz", "zdrow"]):
                    suggested = "Ubezpieczenia"
                elif any(w in ql for w in ["jpk", "ksef", "firm", "faktur", "biznes"]):
                    suggested = "PKO Biznes (Firmowe)"
                st.success(f"✨ Asystent AI podpowiada obszar: **{suggested}**")

            all_cats = ["AML / KYC", "Reklamacje", "Kredyt hipoteczny", "Ubezpieczenia", "PKO Biznes (Firmowe)"]
            idx_cat = all_cats.index(suggested) if suggested in all_cats else 0

            with st.form(key=f"new_doc_form_{is_mobile}"):
                c_cat = st.selectbox("Obszar sprawy", all_cats, index=idx_cat)
                c_title = st.text_input("Krótka nazwa sprawy", placeholder="np. Odnowiona polisa mieszkania 2027")
                c_slot = st.text_input("Jaki dokument chcesz dodać?", value="Dokument PDF lub zdjęcie")
                ok = st.form_submit_button("Utwórz sprawę →", type="primary", use_container_width=True)
                if ok:
                    if not c_title.strip():
                        st.warning("Wpisz krótką nazwę sprawy.")
                    else:
                        nid = f"SPR-2027-{1125 + len(st.session_state.cases)}"
                        zu_labels = {
                            "AML / KYC": {"PL": "Potwierdź tożsamość przez mObywatel / EUDI Wallet", "EN": "Verify via mObywatel / EUDI Wallet", "UA": "Підтвердити через mObywatel / EUDI Wallet"},
                            "Kredyt hipoteczny": {"PL": "Pobierz dane dochodowe przez ZUS UDK / AIS", "EN": "Fetch income via ZUS / AIS", "UA": "Отримати дохід через ZUS / AIS"},
                            "PKO Biznes (Firmowe)": {"PL": "Pobierz faktury automatycznie z KSeF 2.0", "EN": "Connect KSeF 2.0 automatically", "UA": "Підключити KSeF 2.0 автоматично"},
                        }
                        st.session_state.cases.insert(
                            0,
                            {
                                "id": nid,
                                "category": c_cat,
                                "title": {"PL": c_title.strip(), "EN": c_title.strip(), "UA": c_title.strip()},
                                "short_reason": {
                                    "PL": "Sprawa utworzona przez Ciebie — dodaj dokument lub pobierz dane automatycznie.",
                                    "EN": "Created by you — upload your file or fetch data automatically.",
                                    "UA": "Створено вами — додайте файл або отримайте дані автоматично.",
                                },
                                "eta_text": {"PL": "Zwykle odpowiadamy w 1 dzień roboczy", "EN": "Typical review: 1 business day", "UA": "Зазвичай перевіряємо за 1 робочий день"},
                                "status": "Do dosłania",
                                "days_left": 14,
                                "required_slot": c_slot.strip(),
                                "accepted_docs": [],
                                "uploaded_file": None,
                                "channel": "Aplikacja mobilna PKO" if is_mobile else "Serwis internetowy PKO",
                                "nigo_code": None,
                                "internal_flag": None,
                                "zero_upload_label": zu_labels.get(c_cat),
                                "reuse_available": c_cat == "Kredyt hipoteczny",
                                "reuse_used": False,
                                "is_insurance_rodo9": c_cat == "Ubezpieczenia",
                                "requires_maker_checker": c_cat == "AML / KYC",
                                "maker_checked": False,
                                "ai_confidence": 95,
                                "ai_exception_field": None,
                                "forensics_status": "Oczekuje na plik",
                                "updated_at": str(date.today()),
                            },
                        )
                        st.session_state.selected_case_id = nid
                        log_audit(nid, "Klient", f"Utworzono nową sprawę: {c_title.strip()} ({c_cat})")
                        st.rerun()

        # === ZAKŁADKA 3: ARCHIWUM, e-DORĘCZENIA I PROPAGACJA W GRUPIE PKO ===
        with tab3:
            st.markdown("#### 🗂️ Twoje dokumenty, Trwały Nośnik KIR i e-Doręczenia")
            st.dataframe(pd.DataFrame(st.session_state.archive), use_container_width=True, hide_index=True)

            st.markdown("---")
            with st.container(border=True):
                st.markdown("**🪪 Jednorazowa aktualizacja dowodu w całej Grupie PKO**")
                if st.session_state.group_kyc_synced:
                    st.success("✓ Twój aktualny dokument tożsamości został przekazany za Twoją zgodą do PKO TFI oraz Biura Maklerskiego.")
                else:
                    st.write(
                        "Zaktualizowałeś niedawno dokument tożsamości w banku. Czy chcesz jednym kliknięciem przekazać te dane także do "
                        "**PKO TFI** oraz **Biura Maklerskiego PKO**, żeby nie robić tego osobno?"
                    )
                    if st.button("Tak, zaktualizuj w całej Grupie PKO", key=f"sync_grp_{is_mobile}", type="primary"):
                        st.session_state.group_kyc_synced = True
                        log_audit("KYC-GRUPA", "Klient (Zgoda jawna)", "Propagacja aktualizacji dowodu osobistego do PKO TFI i Biura Maklerskiego")
                        st.rerun()

        # Dolna nawigacja aplikacji mobilnej PKO (wersja 2026)
        if is_mobile:
            st.markdown(
                """
                <div class="mobile-bottom-nav">
                    <span>🏠 Start</span>
                    <span>💸 Płatności</span>
                    <span>💳 Produkty</span>
                    <span>✨ Oferta</span>
                    <span class="mobile-nav-active">⋯ Więcej</span>
                </div>
                """,
                unsafe_allow_html=True,
            )


# ==============================================================================
# 2. POKÓJ HIPOTEKI KEF (WSPÓŁKREDYTOBIORCY I POŚREDNIK)
# ==============================================================================
def render_mortgage_room():
    room = st.session_state.mortgage_room
    shared_docs = room["shared_docs"]
    borrowers = room["borrowers"]

    st.markdown(
        f"""
        <div class="hub-hero">
            <h2>Pokój Hipoteki KEF • {room['app_id']}</h2>
            <p>{room['property_desc']} — wspólny pasek postępu i pełna prywatność zarobków każdego współkredytobiorcy.</p>
        </div>
        """,
        unsafe_allow_html=True,
    )

    persona = st.radio(
        "Przełącz uczestnika, aby przetestować barierę prywatności:",
        [
            "👤 Jan Kowalski (Główny wnioskodawca – klient PKO)",
            "🪪 Anna Nowak (Współkredytobiorca – gość mObywatel / EUDI)",
            "🕒 Marek Wiśniewski (Pośrednik – dostęp czasowy)",
        ],
        horizontal=True,
    )
    active_role = "jan" if "Jan" in persona else ("anna" if "Anna" in persona else "broker")

    if active_role == "jan":
        st.info("Widzisz dokumenty wspólne nieruchomości oraz wyłącznie swoje zarobki.")
    elif active_role == "anna":
        st.info("Korzystasz z bezpiecznego dostępu gościnnego przez **mObywatel / EUDI Wallet** — bez zakładania konta w banku.")
    else:
        st.warning(f"Dostęp pośrednika wygasa automatycznie za **{room['broker_days_left']} dni**. Nie widzisz prywatnych zarobków ani raportów BIK klientów.")

    total_items = len(shared_docs) + len(borrowers)
    done_total = sum(1 for d in shared_docs if d["status"] == "Zaakceptowano") + sum(
        1 for b in borrowers.values() if b["status"] == "Zaakceptowano"
    )
    pct = int(round((done_total / total_items) * 100))
    signed_cnt = sum(1 for b in borrowers.values() if b["signed"])

    m1, m2, m3 = st.columns(3)
    m1.metric("Kompletność wniosku", f"{done_total} z {total_items} ({pct}%)")
    if done_total == total_items:
        m2.metric("Ustawowy termin 21 dni", "BIEGNIE (Dzień 1/21)", "Wniosek kompletny — trafił do decyzji")
    else:
        m2.metric("Ustawowy termin 21 dni", "Czeka na komplet", f"Brakuje jeszcze {total_items - done_total} pozycji", delta_color="inverse")
    m3.metric("Podpisy pakietowe mSzafir", f"{signed_cnt} z {len(borrowers)}", "Bezpłatny podpis kwalifikowany")

    st.progress(done_total / total_items, text=f"Postęp kompletowania dokumentów: {pct}%")
    st.divider()

    st.subheader("A. Dokumenty nieruchomości (wspólne dla wszystkich)")
    for doc in shared_docs:
        with st.container(border=True):
            c1, c2 = st.columns([2.2, 1.3])
            with c1:
                st.markdown(f"**{doc['name']}** &nbsp; {get_pill_html(doc['status'])}", unsafe_allow_html=True)
                if doc["method"]:
                    st.caption(f"{doc['method']} • Dodał(a): {doc['uploaded_by']}")
                else:
                    st.caption("Może dodać dowolny wnioskodawca lub pośrednik.")
            with c2:
                if doc["status"] == "Zaakceptowano":
                    st.success("✓ Zaakceptowano")
                else:
                    if doc["zero_upload_label"]:
                        if st.button(f"⚡ {doc['zero_upload_label']}", key=f"mzu_{doc['key']}_{active_role}", type="primary", use_container_width=True):
                            run_security_pipeline(doc["name"], is_signed=True)
                            actor = borrowers[active_role]["name"] if active_role in borrowers else "Marek Wiśniewski (Pośrednik)"
                            doc["status"] = "Zaakceptowano"
                            doc["method"] = "Zero-Upload API (automatycznie)"
                            doc["uploaded_by"] = actor
                            log_audit(room["app_id"], actor, f"Pobrano {doc['name']} przez Zero-Upload")
                            st.rerun()

    st.divider()
    st.subheader("B. Prywatne dochody i BIK (każdy widzi wyłącznie swoje dane)")
    c_jan, c_anna = st.columns(2)
    for col, b_key in [(c_jan, "jan"), (c_anna, "anna")]:
        b = borrowers[b_key]
        with col:
            with st.container(border=True):
                st.markdown(f"**{b['name']}** — *{b['role_label']}*  \n{get_pill_html(b['status'])}", unsafe_allow_html=True)
                st.caption(b["auth_badge"])
                if active_role != b_key:
                    st.markdown(
                        f"""
                        <div class="shield-box">
                            🔒 <strong>Zarobki i raport BIK są prywatne.</strong><br/>
                            Widzisz wyłącznie status kompletności ({b['status']}), bez kwot i podglądu plików tego uczestnika.
                        </div>
                        """,
                        unsafe_allow_html=True,
                    )
                else:
                    st.write(f"**Źródło:** {b['income_summary']}")
                    st.code(b["private_amount"], language=None)
                    if b["status"] == "Zaakceptowano":
                        st.success(f"✓ Zweryfikowano ({b['method']})")
                        if b["valid_until"]:
                            st.caption(f"Strażnik 30 dni: zaświadczenie ważne do {b['valid_until']}")
                    else:
                        if b_key == "anna":
                            st.warning("⏱️ Zaświadczenie PDF wygasa po 30 dniach — wybierz Zero-Upload, aby nie powtarzać wysyłki.")
                        if st.button(f"⚡ {b['zero_upload_label']}", key=f"bzu_{b_key}", type="primary", use_container_width=True):
                            run_security_pipeline(f"Dochód: {b['name']}", is_signed=True)
                            b["status"] = "Zaakceptowano"
                            b["method"] = "Zero-Upload (bez skanu)"
                            b["valid_until"] = str(date.today() + timedelta(days=30))
                            log_audit(room["app_id"], b["name"], "Potwierdzono dochód ścieżką Zero-Upload")
                            st.rerun()

                        b_pdf = st.file_uploader("Lub wgraj wyciąg PDF", type=["pdf"], key=f"bpdf_{b_key}")
                        if b_pdf and st.button(f"Wyślij {b_pdf.name}", key=f"bsend_{b_key}", use_container_width=True):
                            run_security_pipeline(b_pdf.name, is_signed=True)
                            b["status"] = "Zaakceptowano"
                            b["method"] = f"PDF `{b_pdf.name}` (Forensics: Clear)"
                            b["valid_until"] = str(date.today() + timedelta(days=30))
                            log_audit(room["app_id"], b["name"], f"Wgrano PDF {b_pdf.name}; Document Forensics: Clear")
                            st.rerun()

    st.divider()
    st.subheader("C. Pakietowe podpisanie wniosku (bezpłatny podpis mSzafir)")
    with st.container(border=True):
        sc1, sc2 = st.columns(2)
        for col, b_key in [(sc1, "jan"), (sc2, "anna")]:
            b = borrowers[b_key]
            with col:
                if b["signed"]:
                    st.success(f"✓ **{b['name']}**: podpisano mSzafir ({b['signed_at']})")
                else:
                    st.write(f"◷ **{b['name']}**: czeka na podpis pakietu (3 dokumenty)")

        if done_total < total_items:
            st.caption("Podpis mSzafir odblokuje się automatycznie, gdy kompletność osiągnie 100%.")
        elif active_role == "broker":
            st.info("Przełącz widok na Jana Kowalskiego lub Annę Nowak, aby złożyć podpis mSzafir.")
        else:
            cb = borrowers[active_role]
            if not cb["signed"]:
                if st.button(f"✍️ Podpisz pakiet podpisem kwalifikowanym mSzafir ({cb['name']})", type="primary", use_container_width=True):
                    with st.spinner("Autoryzacja podpisu kwalifikowanego mSzafir (KIR)..."):
                        time.sleep(0.5)
                    cb["signed"] = True
                    cb["signed_at"] = str(date.today())
                    log_audit(room["app_id"], cb["name"], "Złożono pakietowy podpis kwalifikowany mSzafir")
                    st.rerun()

        if all(b["signed"] for b in borrowers.values()):
            st.balloons()
            st.success("🎉 Kompletny wniosek Cyfrowej Hipoteki KEF został podpisany przez obu wnioskodawców i przekazany do decyzji!")


# ==============================================================================
# 3. KOKPIT PRACOWNIKA 360° (ANALITYK BACK-OFFICE AI + DORADCA CRM / ODDZIAŁ)
# ==============================================================================
def render_employee_cockpit():
    st.markdown(
        """
        <div class="hub-hero">
            <h2>Kokpit Pracownika 360° — Suwerenne AI i Obsługa Hybrydowa</h2>
            <p>Weryfikacja wyjątków zamiast ręcznego przepisywania PDF-ów • Podgląd wiadomości klienta na żywo • Tarcza art. 9 RODO</p>
        </div>
        """,
        unsafe_allow_html=True,
    )

    cases = st.session_state.cases
    k1, k2, k3, k4 = st.columns(4)
    k1.metric("Aktywne sprawy klienta", len(cases))
    k2.metric("Czeka na weryfikację", sum(1 for c in cases if c["status"] == "W weryfikacji"))
    k3.metric("Zwrócone (NIGO)", sum(1 for c in cases if c["status"] == "Do poprawy"))
    k4.metric("Zaakceptowane", sum(1 for c in cases if c["status"] == "Zaakceptowano"))

    ex_tab1, ex_tab2, ex_tab3 = st.tabs([
        "🧠 Stanowisko Analityka Back-Office (AI Review)",
        "🎧 Doradca CRM / Oddział (Widok 360° + Assisted Upload)",
        "📜 Ślad audytowy (DORA / AI Act)",
    ])

    # === TAB 1: ANALITYK BACK-OFFICE ("REVIEW INSTEAD OF ASSEMBLY") ===
    with ex_tab1:
        case_labels = [f"{c['id']} • {c['category']} — {c['status']}" for c in cases]
        pick = st.selectbox("Wybierz teczkę sprawy do weryfikacji:", case_labels, key="bo_pick")
        cid = pick.split(" • ")[0]
        case_obj = find_case(cid)

        left_pdf, right_dec = st.columns([1.25, 1.05])

        with left_pdf:
            st.markdown(f"#### Teczka: {case_obj['id']} ({case_obj['category']})")
            st.markdown(
                f"{get_pill_html(case_obj['status'])} &nbsp; "
                f"<span class='pill pill-ai'>✨ Document Forensics: {case_obj['forensics_status']}</span>",
                unsafe_allow_html=True,
            )

            # Stan "Nieaktualne" po dosłaniu nowszego pliku (standard AI Design Systems 2027)
            if st.session_state.ai_stale_summary and case_obj["status"] == "W weryfikacji":
                st.warning("🔄 **Podsumowanie AI jest nieaktualne** — klient dosłał nowszy plik. Kliknij poniżej, aby odświeżyć odczyt.")
                if st.button("Odśwież analizę Suwerennego AI", key="refresh_ai"):
                    st.session_state.ai_stale_summary = False
                    case_obj["ai_confidence"] = 97
                    case_obj["ai_exception_field"] = None
                    log_audit(case_obj["id"], "Suwerenny Agent AI (v2.4)", "Odświeżono analizę po dosłaniu nowego pliku — 7/7 pól zgodnych")
                    st.rerun()

            if case_obj["internal_flag"]:
                st.error(f"🚨 **Wewnętrzna eskalacja (niewidoczna dla klienta):** {case_obj['internal_flag']}")

            # Twarda zapora art. 9 RODO dla PKO Ubezpieczenia
            if case_obj["is_insurance_rodo9"]:
                st.markdown(
                    """
                    <div class="rbac-shield">
                        <strong>🔒 Dokument medyczny chroniony (PKO Ubezpieczenia)</strong><br/>
                        Status: Oczekuje / w terminie. Ze względu na ochronę danych o zdrowiu (art. 9 RODO)
                        oraz tajemnicę ubezpieczeniową treść pliku widzi wyłącznie zespół likwidacji szkód PKO TU S.A.
                    </div>
                    """,
                    unsafe_allow_html=True,
                )
            else:
                # Zasada „Wyjątek na wierzchu” + kalibracja pewności AI
                if case_obj["ai_exception_field"]:
                    st.error(
                        f"**▲ 1 pole do sprawdzenia (pewność AI: {case_obj['ai_confidence']}%)**  \n"
                        f"{case_obj['ai_exception_field']}"
                    )
                else:
                    st.success(f"✓ **Brak wyjątków — wszystkie pola zgodne (pewność AI: {case_obj['ai_confidence']}%)**")

                with st.expander("✓ 6 z 7 pól zgodnych z systemem bankowym (Wypełnione przez AI) — rozwiń"):
                    st.markdown(
                        "- **Wnioskodawca:** Jan Kowalski *(zgodne z CIF • Wypełnione przez AI)*\n"
                        "- **Numer sprawy:** " + case_obj["id"] + " *(zgodne)*\n"
                        "- **Format i podpis:** zweryfikowano w strefie Zero-Trust (OChK)\n"
                        "- **Spójność arytmetyczna:** brak rozbieżności"
                    )

                # Podgląd dokumentu z cytowaniem fragmentu
                st.markdown("**Podgląd dokumentu i cytowanie dowodu AI:**")
                fname = case_obj["uploaded_file"] or "Brak wgranego pliku (oczekuje na klienta)"
                hl_block = (
                    f"<div class='pdf-highlight'>📌 Cytowanie AI (str. 2): „Składka roczna 1 450 zł — [brak pieczęci opłaty i klauzuli cesji na PKO BP]”</div>"
                    if case_obj["ai_exception_field"]
                    else "<div style='opacity:0.75;margin-top:6px;'>✓ Brak podświetlonych anomalii w treści dokumentu.</div>"
                )
                st.markdown(
                    f"""
                    <div class="pdf-preview">
                        <strong>📄 Plik:</strong> <code>{fname}</code><br/>
                        <strong>Kanał wpływu:</strong> {case_obj['channel']} • <strong>Aktualizacja:</strong> {case_obj['updated_at']}
                        {hl_block}
                    </div>
                    """,
                    unsafe_allow_html=True,
                )

        with right_dec:
            with st.container(border=True):
                st.markdown("#### Decyzja analityka (1-klik + kontrola)")

                # Maker-Checker dla spraw AML
                can_approve = True
                if case_obj["requires_maker_checker"] and not case_obj["maker_checked"]:
                    st.info("👥 **Wymagana kontrola drugiej pary oczu (Maker-Checker AML):** przed akceptacją potwierdź weryfikację.")
                    case_obj["maker_checked"] = st.checkbox("Potwierdzam kontrolę drugiej pary oczu (Checker)", key=f"mc_{case_obj['id']}")
                    can_approve = case_obj["maker_checked"]

                if st.button("✅ Zaakceptuj dokument", type="primary", disabled=not can_approve, use_container_width=True):
                    case_obj["status"] = "Zaakceptowano"
                    case_obj["nigo_code"] = None
                    case_obj["internal_flag"] = None
                    case_obj["ai_exception_field"] = None
                    case_obj["updated_at"] = str(date.today())
                    doc_lbl = case_obj["uploaded_file"] or case_obj["required_slot"]
                    case_obj["accepted_docs"].append(f"{doc_lbl} (zaakceptowano)")
                    add_to_archive(case_obj, doc_lbl, case_obj["channel"])
                    log_audit(case_obj["id"], "Analityk Back-Office", f"Zaakceptowano dokument ({doc_lbl})")
                    st.success("Zaakceptowano — status w aplikacji klienta zmienił się na żywo.")
                    st.rerun()

                st.markdown("---")
                st.markdown("**Lub zwróć do poprawy (zamknięta taksonomia NIGO):**")
                nigo_choice = st.selectbox(
                    "Wybierz kod przyczyny zwrotu:",
                    list(NIGO_CODES.keys()),
                    format_func=lambda k: NIGO_CODES[k]["label"],
                    key="nigo_sel",
                )
                n_info = NIGO_CODES[nigo_choice]

                # Podgląd dokładnej wiadomości „PKO Prosto”, jaką zobaczy klient!
                st.markdown(f"**Podgląd wiadomości dla klienta (język aktywny: {lang}):**")
                if n_info["is_sec"]:
                    st.warning(
                        f"🛡️ **Blokada Anti-Fraud aktywna:** pole opisu zablokowane, aby nie ujawniać reguł wykrywania fałszerstw.\n\n"
                        f"**Klient zobaczy wyłącznie:** *„{n_info['title'][lang]} — {n_info['msg'][lang]}”*"
                    )
                else:
                    st.info(f"**{n_info['title'][lang]}**  \n{n_info['msg'][lang]}")

                if st.button("🔁 Wyślij zwrot „Popraw” do klienta", use_container_width=True):
                    case_obj["status"] = "Do poprawy"
                    case_obj["nigo_code"] = nigo_choice
                    case_obj["updated_at"] = str(date.today())
                    if n_info["is_sec"]:
                        case_obj["internal_flag"] = "CICHA ESKALACJA ANTI-FRAUD (NIGO-SEC-01) — podejrzenie ingerencji w PDF"
                        log_audit(case_obj["id"], "Analityk Back-Office", "Zwrócono kodem NIGO-SEC-01 + cicha eskalacja Anti-Fraud")
                    else:
                        case_obj["internal_flag"] = None
                        log_audit(case_obj["id"], "Analityk Back-Office", f"Zwrócono kodem {nigo_choice} (wysłano szablon PKO Prosto: {lang})")
                    st.warning("Wysłano zwrot. Przełącz na widok Klienta, aby zobaczyć efekt „Popraw”.")
                    st.rerun()

    # === TAB 2: DORADCA CRM / ODDZIAŁ (WIDOK 360° + ASSISTED UPLOAD) ===
    with ex_tab2:
        st.markdown("#### Wspólny widok 360° dla Infolinii i Oddziałów")
        st.caption("Konsultant widzi dokładnie te same statusy i terminy SLA co klient w aplikacji — bez przełączania systemów.")

        df_360 = pd.DataFrame(
            [
                {
                    "ID": c["id"],
                    "Obszar": c["category"],
                    "Sprawa": c["title"]["PL"],
                    "Status": c["status"],
                    "SLA / Info": c["eta_text"]["PL"],
                    "Dostęp do pliku (RBAC)": "🔒 Zablokowany (art. 9 RODO)" if c["is_insurance_rodo9"] else "✓ Metadane / Podgląd",
                }
                for c in cases
            ]
        )
        st.dataframe(df_360, use_container_width=True, hide_index=True)

        st.markdown("---")
        col_a, col_b = st.columns(2)
        with col_a:
            with st.container(border=True):
                st.markdown("#### 🏢 Assisted Upload w oddziale")
                st.write(
                    "Gdy klient (np. senior) przyniesie papierowy dokument do placówki, doradca skanuje go prosto do właściwego slotu w Hubie. "
                    "Alert „Wymaga Twojej uwagi” w aplikacji klienta znika natychmiast."
                )
                open_cases = [c for c in cases if c["status"] != "Zaakceptowano" and not c["is_insurance_rodo9"]]
                if open_cases:
                    au_pick = st.selectbox(
                        "Wybierz otwartą sprawę klienta:",
                        [f"{c['id']} — {c['category']}" for c in open_cases],
                        key="au_sel",
                    )
                    au_id = au_pick.split(" — ")[0]
                    if st.button("🖨️ Zarejestruj skan z oddziału (Assisted Upload)", type="primary", use_container_width=True):
                        target = find_case(au_id)
                        target["uploaded_file"] = f"skan_oddzial_rzeszow_{au_id}.pdf"
                        target["status"] = "W weryfikacji"
                        target["nigo_code"] = None
                        target["channel"] = "Oddział PKO (Assisted Upload)"
                        target["updated_at"] = str(date.today())
                        log_audit(au_id, "Doradca w oddziale", "Wykonano Assisted Upload — wygaszono alert w aplikacji klienta")
                        st.success(f"Dokument przypisany do sprawy {au_id}. Klient otrzymał potwierdzenie wpływu.")
                        st.rerun()
                else:
                    st.success("Wszystkie sprawy klienta zostały już obsłużone.")

        with col_b:
            with st.container(border=True):
                st.markdown("#### 🎧 Wsparcie zdalne (Read-Only Co-Browsing)")
                st.write(
                    "Podczas rozmowy na infolinii doradca może wysłać uwierzytelnionemu klientowi powiadomienie Push otwierające właściwy slot "
                    "i uruchomić podgląd ekranu w trybie **tylko do odczytu** (z maskowaniem pól wrażliwych)."
                )
                if st.button("📲 Wyślij Push z bezpośrednim linkiem do slotu w aplikacji", use_container_width=True):
                    log_audit("CRM-CO-BROWSE", "Konsultant Contact Center", "Wysłano uwierzytelniony Push do otwartej sprawy klienta")
                    st.info("✓ Wysłano powiadomienie Push do aplikacji mobilnej PKO. Zdalne klikanie za klienta pozostaje zablokowane (polityka antyphishingowa).")

    # === TAB 3: ŚLAD AUDYTOWY ===
    with ex_tab3:
        st.markdown("#### Niezmienny rejestr zdarzeń (DORA / AI Act / RODO)")
        st.dataframe(pd.DataFrame(st.session_state.audit_log), use_container_width=True, hide_index=True)


# ==============================================================================
# 4. KALKULATOR ROI I BUSINESS CASE (ZARZĄD / CFO)
# ==============================================================================
def render_roi_calculator():
    st.markdown(
        """
        <div class="hub-hero">
            <h2>Kalkulator ROI i Business Case — Centrum Spraw i Dokumentów</h2>
            <p>Symulacja uwolnionych etatów (FTE), oszczędności OPEX i okresu zwrotu inwestycji (bez uwzględniania unikniętych kar i fraudów).</p>
        </div>
        """,
        unsafe_allow_html=True,
    )

    p1, p2 = st.columns(2)
    with p1:
        st.button("🎯 Fala 1 MVP: AML + Reklamacje (50 tys. spraw/mies.)", on_click=apply_preset_mvp, use_container_width=True)
    with p2:
        st.button("🏦 Pełna skala: 4 domeny (100 tys. spraw/mies. / 1,2 mln rok)", on_click=apply_preset_full, use_container_width=True)

    st.divider()
    left, right = st.columns([1.05, 1.35])

    with left:
        st.subheader("Parametry operacyjne")
        vol = st.slider("Liczba spraw dokumentowych miesięcznie", 5000, 200000, step=5000, key="roi_vol")
        avg_min = st.slider("Średni czas ręcznej obsługi 1 sprawy (min)", 3, 45, step=1, key="roi_avg_min")
        nigo_rate = st.slider("Obecny odsetek zwrotów NIGO (%)", 5, 50, step=1, key="roi_nigo_rate")
        nigo_min = st.slider("Dodatkowy czas obsługi 1 zwrotu NIGO (min)", 3, 30, step=1, key="roi_nigo_min")
        nigo_red = st.slider("Redukcja zwrotów NIGO dzięki Hubowi (%)", 10, 80, step=5, key="roi_nigo_red")
        auto_rate = st.slider("Automatyzacja / Zero-Upload / STP (%)", 10, 85, step=5, key="roi_auto_rate")

        with st.expander("Założenia kosztowe (FTE, CAPEX, OPEX)", expanded=True):
            fte_cost = st.number_input("Pełny koszt 1 etatu rocznie (PLN, 1 680 h prod.)", 60000, 300000, step=5000, key="roi_fte_cost")
            capex_mln = st.number_input("CAPEX wdrożenia (mln PLN)", 0.5, 60.0, step=0.5, key="roi_capex")
            opex_mln = st.number_input("Roczny OPEX utrzymania (mln PLN)", 0.1, 20.0, step=0.5, key="roi_opex")

    asis_std_h = vol * (avg_min / 60.0)
    asis_nigo_h = vol * (nigo_rate / 100.0) * (nigo_min / 60.0)
    asis_tot_h = asis_std_h + asis_nigo_h

    tobe_std_h = asis_std_h * (1.0 - auto_rate / 100.0)
    tobe_nigo_h = asis_nigo_h * (1.0 - nigo_red / 100.0)
    tobe_tot_h = tobe_std_h + tobe_nigo_h

    saved_h_mo = asis_tot_h - tobe_tot_h
    saved_h_yr = saved_h_mo * 12.0
    fte_freed = saved_h_yr / 1680.0
    gross_mln = (fte_freed * fte_cost) / 1_000_000.0
    net_mln = gross_mln - opex_mln
    payback = (capex_mln / net_mln) * 12.0 if net_mln > 0 else None

    with right:
        st.subheader("Efekt biznesowy (na żywo)")
        m1, m2 = st.columns(2)
        m1.metric("Zaoszczędzone godziny", f"{saved_h_mo:,.0f} h / mies.".replace(",", " "), f"{saved_h_yr:,.0f} h / rok".replace(",", " "))
        m2.metric("Uwolnione etaty (FTE)", f"{fte_freed:,.1f} FTE", f"-{(saved_h_mo / asis_tot_h * 100):.1f}% pracochłonności")

        m3, m4 = st.columns(2)
        m3.metric("Oszczędność operacyjna (brutto)", f"{gross_mln:.2f} mln zł / rok", f"Netto po OPEX: {net_mln:+.2f} mln zł / rok")
        m4.metric("Okres zwrotu (z samego OPEX)", f"{payback:.1f} mies." if payback else "Brak zwrotu", f"CAPEX {capex_mln:.1f} mln | OPEX {opex_mln:.1f} mln")

        st.markdown("#### Miesięczna pracochłonność: Przed (As-Is) vs Po (To-Be)")
        bar_df = pd.DataFrame(
            {
                "Obsługa standardowa (h/mies.)": [round(asis_std_h, 1), round(tobe_std_h, 1)],
                "Poprawki NIGO (h/mies.)": [round(asis_nigo_h, 1), round(tobe_nigo_h, 1)],
            },
            index=["1. Przed wdrożeniem (As-Is)", "2. Po wdrożeniu (To-Be)"],
        )
        bar_colors = ["#70A8FF", "#FF6B7A"] if st.session_state.dark_mode else ["#003574", "#C60017"]
        st.bar_chart(bar_df, color=bar_colors, height=320)

        summary_df = pd.DataFrame(
            [
                {"Wskaźnik": "Sprawy miesięcznie", "Wartość": vol},
                {"Wskaźnik": "Oszczędność godzin / rok", "Wartość": round(saved_h_yr, 1)},
                {"Wskaźnik": "Uwolnione FTE", "Wartość": round(fte_freed, 2)},
                {"Wskaźnik": "Oszczędność brutto (mln PLN/rok)", "Wartość": round(gross_mln, 2)},
                {"Wskaźnik": "Oszczędność netto po OPEX (mln PLN/rok)", "Wartość": round(net_mln, 2)},
                {"Wskaźnik": "Zwrot z samego OPEX (mies.)", "Wartość": round(payback, 1) if payback else "N/A"},
            ]
        )
        st.download_button(
            "⬇️ Pobierz wyniki symulacji (CSV)",
            data=summary_df.to_csv(index=False).encode("utf-8-sig"),
            file_name="PKO_Centrum_Spraw_ROI.csv",
            mime="text/csv",
            use_container_width=True,
        )


# ==============================================================================
# ROUTING GŁÓWNY
# ==============================================================================
if mode == "📱 Klient – Aplikacja mobilna PKO":
    render_client_view(is_mobile=True)
elif mode == "💻 Klient – Serwis internetowy PKO":
    render_client_view(is_mobile=False)
elif mode == "🏠 Pokój Hipoteki KEF (Współkredytobiorcy)":
    render_mortgage_room()
elif mode == "🛡️ Kokpit Pracownika 360° (AI + CRM)":
    render_employee_cockpit()
else:
    render_roi_calculator()
    ```
