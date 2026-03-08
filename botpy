import requests, asyncio
from telegram import Update, InlineKeyboardButton, InlineKeyboardMarkup
from telegram.ext import ApplicationBuilder, CommandHandler, ContextTypes, CallbackQueryHandler

BOT_TOKEN = "8567694485:AAFcCkAhU7ZoqO0Fg81l8ItOHhEGSlqMlOw"

# === CROSSHAIRS (o‘zgarmagan) ===
crosshairs = {
    "s1mple": {
        "aim": "CSGO-s5Qbj-nvF89-cJjDd-mRdSG-5Yt4N",
        "console": """cl_crosshairthickness 1
cl_crosshaircolor 2
cl_crosshair_drawoutline 1
cl_crosshair_outlinethickness 1
cl_crosshairalpha 255
cl_crosshairdot 0
cl_crosshair_t 0
cl_crosshairusealpha 1
cl_crosshair_dynamic_splitdist 7
cl_crosshair_dynamic_maxdist_splitratio 0.35
cl_crosshair_dynamic_splitalpha_innermod 1
cl_crosshair_dynamic_splitalpha_outermod 0.5
cl_crosshair_dynamic_splitthickness 1
cl_crosshair_recoil 0
cl_crosshair_friendly_warning 0
cl_crosshair_sniper_width 1
cl_crosshairgap_useweaponvalue 0
cl_crosshairthickness_useweaponvalue 0"""
    },
    "NiKo": {
        "aim": "CSGO-jZEM9-7LFM5-VEqXb-Gh73i-3oAQL",
        "console": """cl_crosshairthickness 1
cl_crosshaircolor 2
cl_crosshair_drawoutline 1
cl_crosshair_outlinethickness 1
cl_crosshairalpha 255
cl_crosshairdot 0
cl_crosshair_t 0
cl_crosshairusealpha 1
cl_crosshair_dynamic_splitdist 7
cl_crosshair_dynamic_maxdist_splitratio 0.35
cl_crosshair_dynamic_splitalpha_innermod 1
cl_crosshair_dynamic_splitalpha_outermod 0.5
cl_crosshair_dynamic_splitthickness 1
cl_crosshair_recoil 0
cl_crosshair_friendly_warning 0
cl_crosshair_sniper_width 1
cl_crosshairgap_useweaponvalue 0
cl_crosshairthickness_useweaponvalue 0"""
    },
    "ZywOo": {
        "aim": "CSGO-BxYA4-u8xrB-voGTj-t6Jyr-ruWPA",
        "console": """cl_crosshairthickness 1
cl_crosshaircolor 2
cl_crosshair_drawoutline 1
cl_crosshair_outlinethickness 1
cl_crosshairalpha 255
cl_crosshairdot 0
cl_crosshair_t 0
cl_crosshairusealpha 1
cl_crosshair_dynamic_splitdist 7
cl_crosshair_dynamic_maxdist_splitratio 0.35
cl_crosshair_dynamic_splitalpha_innermod 1
cl_crosshair_dynamic_splitalpha_outermod 0.5
cl_crosshair_dynamic_splitthickness 1
cl_crosshair_recoil 0
cl_crosshair_friendly_warning 0
cl_crosshair_sniper_width 1
cl_crosshairgap_useweaponvalue 0
cl_crosshairthickness_useweaponvalue 0"""
    },
    "donk": {
        "aim": "CSGO-s5Qbj-nvF89-cJjDd-mRdSG-5Yt4N",
        "console": """cl_crosshairthickness 1
cl_crosshaircolor 2
cl_crosshair_drawoutline 1
cl_crosshair_outlinethickness 1
cl_crosshairalpha 255
cl_crosshairdot 0
cl_crosshair_t 0
cl_crosshairusealpha 1
cl_crosshair_dynamic_splitdist 7
cl_crosshair_dynamic_maxdist_splitratio 0.35
cl_crosshair_dynamic_splitalpha_innermod 1
cl_crosshair_dynamic_splitalpha_outermod 0.5
cl_crosshair_dynamic_splitthickness 1
cl_crosshair_recoil 0
cl_crosshair_friendly_warning 0
cl_crosshair_sniper_width 1
cl_crosshairgap_useweaponvalue 0
cl_crosshairthickness_useweaponvalue 0"""
    },
    "xantares": {
        "aim": "CSGO-xbpe2-E24RJ-YXNuO-pQvt8-ppNAK",
        "console": """cl_crosshairthickness 1
cl_crosshaircolor 2
cl_crosshair_drawoutline 1
cl_crosshair_outlinethickness 1
cl_crosshairalpha 255
cl_crosshairdot 0
cl_crosshair_t 0
cl_crosshairusealpha 1
cl_crosshair_dynamic_splitdist 7
cl_crosshair_dynamic_maxdist_splitratio 0.35
cl_crosshair_dynamic_splitalpha_innermod 1
cl_crosshair_dynamic_splitalpha_outermod 0.5
cl_crosshair_dynamic_splitthickness 1
cl_crosshair_recoil 0
cl_crosshair_friendly_warning 0
cl_crosshair_sniper_width 1
cl_crosshairgap_useweaponvalue 0
cl_crosshairthickness_useweaponvalue 0"""
    },
    "Xertion": {
        "aim": "CSGO-usVDK-dBUVN-j4Ffp-POw9z-DLpYF",
        "console": """cl_crosshairthickness 1
cl_crosshaircolor 2
cl_crosshair_drawoutline 1
cl_crosshair_outlinethickness 1
cl_crosshairalpha 255
cl_crosshairdot 0
cl_crosshair_t 0
cl_crosshairusealpha 1
cl_crosshair_dynamic_splitdist 7
cl_crosshair_dynamic_maxdist_splitratio 0.35
cl_crosshair_dynamic_splitalpha_innermod 1
cl_crosshair_dynamic_splitalpha_outermod 0.5
cl_crosshair_dynamic_splitthickness 1
cl_crosshair_recoil 0
cl_crosshair_friendly_warning 0
cl_crosshair_sniper_width 1
cl_crosshairgap_useweaponvalue 0
cl_crosshairthickness_useweaponvalue 0"""
    },
    "insani": {
        "aim": "CSGO-krPUU-EAyRn-K5NCP-Q5kVC-z2urD",
        "console": """cl_crosshairthickness 1
cl_crosshaircolor 2
cl_crosshair_drawoutline 1
cl_crosshair_outlinethickness 1
cl_crosshairalpha 255
cl_crosshairdot 0
cl_crosshair_t 0
cl_crosshairusealpha 1
cl_crosshair_dynamic_splitdist 7
cl_crosshair_dynamic_maxdist_splitratio 0.35
cl_crosshair_dynamic_splitalpha_innermod 1
cl_crosshair_dynamic_splitalpha_outermod 0.5
cl_crosshair_dynamic_splitthickness 1
cl_crosshair_recoil 0
cl_crosshair_friendly_warning 0
cl_crosshair_sniper_width 1
cl_crosshairgap_useweaponvalue 0
cl_crosshairthickness_useweaponvalue 0"""
    },
    "frozen": {
        "aim": "CSGO-CVN3f-b4o5k-5m9LT-45v9z-ZO88F",
        "console": """cl_crosshairthickness 1
cl_crosshaircolor 2
cl_crosshair_drawoutline 1
cl_crosshair_outlinethickness 1
cl_crosshairalpha 255
cl_crosshairdot 0
cl_crosshair_t 0
cl_crosshairusealpha 1
cl_crosshair_dynamic_splitdist 7
cl_crosshair_dynamic_maxdist_splitratio 0.35
cl_crosshair_dynamic_splitalpha_innermod 1
cl_crosshair_dynamic_splitalpha_outermod 0.5
cl_crosshair_dynamic_splitthickness 1
cl_crosshair_recoil 0
cl_crosshair_friendly_warning 0
cl_crosshair_sniper_width 1
cl_crosshairgap_useweaponvalue 0
cl_crosshairthickness_useweaponvalue 0"""
    },
    "Twistzz": {
        "aim": "CSGO-zWRiZ-W5HP2-N4e2z-AVQTL-kj74E",
        "console": """cl_crosshairthickness 1
cl_crosshaircolor 2
cl_crosshair_drawoutline 1
cl_crosshair_outlinethickness 1
cl_crosshairalpha 255
cl_crosshairdot 0
cl_crosshair_t 0
cl_crosshairusealpha 1
cl_crosshair_dynamic_splitdist 7
cl_crosshair_dynamic_maxdist_splitratio 0.35
cl_crosshair_dynamic_splitalpha_innermod 1
cl_crosshair_dynamic_splitalpha_outermod 0.5
cl_crosshair_dynamic_splitthickness 1
cl_crosshair_recoil 0
cl_crosshair_friendly_warning 0
cl_crosshair_sniper_width 1
cl_crosshairgap_useweaponvalue 0
cl_crosshairthickness_useweaponvalue 0"""
    },

}
def get_crosshair(player_name):
    return crosshairs.get(player_name, {"aim": "❌ Crosshair topilmadi", "console": "❌ Console kod topilmadi"})

# === RASKIT LINKS ===
raskit_links = {
    "dust2": "https://www.youtube.com/watch?v=Bc0WFG-fU4w",   
    "nuke": "https://www.youtube.com/watch?v=4UObn0ss2ds", 
    "mirage": "https://www.youtube.com/watch?v=AKuqMLnB07U",  
    "vertigo": "https://www.youtube.com/watch?v=4xmnUiruV-Y",
    "train": "https://www.youtube.com/watch?v=rKWeOfcTN44",
    "anubis": "https://www.youtube.com/watch?v=YppqNLtB1Lw",
    "inferno": "https://www.youtube.com/watch?v=mIjkB4Zt2sA"  
}

async def animate_progress(query, final_text, reply_markup=None):
    frames = ["█▒▒▒▒▒", "██▒▒▒▒", "███▒▒▒", "████▒▒", "█████▒", "██████"]
    for f in frames:
        await query.edit_message_text(f"⏳ Loading {f}")
        await asyncio.sleep(0.3)
    await query.edit_message_text(final_text, reply_markup=reply_markup)

async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    keyboard = [
        [InlineKeyboardButton("☠️Aim code pro gamers☠", callback_data="menu_crosshair")],
        [InlineKeyboardButton("💨 Smoke Raskits", callback_data="menu_raskit")]
    ]
    await update.message.reply_text("📋 Menu:", reply_markup=InlineKeyboardMarkup(keyboard))

async def button_handler(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query
    await query.answer()

    if query.data == "menu_crosshair":
        player_buttons = [
            [InlineKeyboardButton("s1mple", callback_data="crosshair_s1mple"),
             InlineKeyboardButton("NiKo", callback_data="crosshair_NiKo")],
            [InlineKeyboardButton("ZywOo", callback_data="crosshair_ZywOo"),
             InlineKeyboardButton("m0NESY", callback_data="crosshair_m0NESY")],
            [InlineKeyboardButton("donk", callback_data="crosshair_donk"),
             InlineKeyboardButton("xantares", callback_data="crosshair_xantares")],
            [InlineKeyboardButton("Xertion", callback_data="crosshair_Xertion"),
             InlineKeyboardButton("insani", callback_data="crosshair_insani")],
            [InlineKeyboardButton("frozen", callback_data="crosshair_frozen"),
             InlineKeyboardButton("Twistzz", callback_data="crosshair_Twistzz")],
            [InlineKeyboardButton("⬅️ Menu", callback_data="menu_main")]
        ]
        await query.edit_message_text("☠Pro gamers☠:", reply_markup=InlineKeyboardMarkup(player_buttons))

    elif query.data.startswith("crosshair_"):
        player = query.data.replace("crosshair_", "")
        data = get_crosshair(player)
        text = f"{player} crosshair:\n{data['aim']}\n\nConsole codes:\n{data['console']}"
        await animate_progress(query, text,
                               reply_markup=InlineKeyboardMarkup([[InlineKeyboardButton("⬅️ Menu", callback_data="menu_main")]]))

    elif query.data == "menu_raskit":
        maps_buttons = [
            [InlineKeyboardButton("Dust2", callback_data="raskit_dust2"),
             InlineKeyboardButton("Mirage", callback_data="raskit_mirage")],
            [InlineKeyboardButton("Inferno", callback_data="raskit_inferno")],
            [InlineKeyboardButton("Vertigo", callback_data="raskit_vertigo")],
            [InlineKeyboardButton("Train", callback_data="raskit_train")],
            [InlineKeyboardButton("Anubis", callback_data="raskit_anubis")],
            [InlineKeyboardButton("Nuke", callback_data="raskit_nuke")],
            [InlineKeyboardButton("⬅️ Menu", callback_data="menu_main")]
        ]
        await query.edit_message_text("💨 Map?:", reply_markup=InlineKeyboardMarkup(maps_buttons))

    elif query.data.startswith("raskit_"):
        map_name = query.data.replace("raskit_", "")
        link = raskit_links.get(map_name, "❌ Link topilmadi")
        text = f"{map_name.capitalize()} raskitlar:\n{link}"
        await animate_progress(query, text,
                               reply_markup=InlineKeyboardMarkup([[InlineKeyboardButton("⬅️ Menu", callback_data="menu_raskit")]]))

    elif query.data == "menu_main":
        keyboard = [
            [InlineKeyboardButton("☠️Aim code pro gamers☠", callback_data="menu_crosshair")],
            [InlineKeyboardButton("💨 Raskitlar", callback_data="menu_raskit")]
        ]
        await query.edit_message_text("📋 Menu:", reply_markup=InlineKeyboardMarkup(keyboard))

# === MAIN ===
def main():
    app = ApplicationBuilder().token(BOT_TOKEN).build()
    app.add_handler(CommandHandler("start", start))
    app.add_handler(CallbackQueryHandler(button_handler))
    app.run_polling()

if __name__ == "__main__":
    main()
