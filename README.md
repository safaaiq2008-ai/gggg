import telebot
from telebot.types import InlineKeyboardMarkup, InlineKeyboardButton
import yt_dlp
import os

TOKEN = ""

bot = telebot.TeleBot(TOKEN)

@bot.message_handler(func=lambda m: True)
def music(message):

    text = message.text.lower().strip()

    # يقبل أي كلمة قبل الاسم
    if text.startswith("اطيني"):
        song = text.replace("اطيني", "").strip()
    elif text.startswith("هات"):
        song = text.replace("هات", "").strip()
    elif text.startswith("اريد"):
        song = text.replace("اريد", "").strip()
    elif text.startswith("جيب"):
        song = text.replace("جيب", "").strip()
    elif text.startswith("+"):
        song = text.replace("+", "").strip()
    else:
        return

    if not song:
        bot.reply_to(message, "🎧 اكتب اسم الأغنية")
        return

    wait = bot.reply_to(message, "🔎 جارِ البحث عن الأغنية...")

    ydl_opts = {
        "format": "bestaudio/best",
        "quiet": True,
        "noplaylist": True,
        "default_search": "ytsearch",
        "outtmpl": "%(title)s.%(ext)s"
    }

    try:
        with yt_dlp.YoutubeDL(ydl_opts) as ydl:

            info = ydl.extract_info(song, download=True)

            if not info or "entries" not in info or not info["entries"]:
                bot.edit_message_text("❌ ما لگيت الأغنية", message.chat.id, wait.message_id)
                return

            data = info["entries"][0]
            file_name = ydl.prepare_filename(data)

        keyboard = InlineKeyboardMarkup()
        keyboard.add(
            InlineKeyboardButton("✨  ✨", url="https://t.me/U_0780")
        )

        audio = open(file_name, "rb")

        bot.send_audio(
            message.chat.id,
            audio,
            title=data.get("title", "Song"),
            performer=data.get("uploader", "Unknown"),
            reply_markup=keyboard
        )

        audio.close()
        os.remove(file_name)

        bot.delete_message(message.chat.id, wait.message_id)

    except Exception as e:
        bot.reply_to(message, "❌ ما لگيت الأغنية")

print("Bot Started")
bot.infinity_polling()
