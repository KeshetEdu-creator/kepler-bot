import logging
import os
from aiogram import Bot, Dispatcher, executor, types

API_TOKEN = os.getenv("API_TOKEN")  # הטוקן נקרא ממשתנה סביבה ב-Railway

logging.basicConfig(level=logging.INFO)

bot = Bot(token=API_TOKEN)
dp = Dispatcher(bot)

# === תכנים ===
law1 = (
    "📜 *חוק קפלר הראשון* – מסלולו של כוכב לכת סביב השמש הוא אליפטי, "
    "כאשר השמש נמצאת באחד המוקדים של האליפסה.\n"
    "🔍 אליפסה: חצי־ציר ראשי a, חצי־ציר משני b, ואקסצנטריות e.\n"
    "_מעגל הוא מקרה פרטי עם e=0._"
)

law2 = (
    "📜 *חוק קפלר השני* – הרדיוס־וקטור מהשמש לכוכב לכת מכסה שטחים שווים בזמנים שווים.\n"
    "⚙️ משמעות: כוכב לכת נע מהר יותר בפריהליון ואיטי יותר באפהליון.\n"
    "💡 נובע משימור התנע הזוויתי."
)

law3 = (
    "📜 *חוק קפלר השלישי* – עבור גרמי שמיים סביב אותה שמש:\n"
    "`T² ∝ a³`\n"
    "בגרסה ניוטונית: `T² = (4π² / GM) * a³`\n"
    "📈 מאפשר לחשב תקופות או מרחקים במסלול."
)

gravity = (
    "🌍 *חוק הכבידה האוניברסלי* – ניוטון הראה שהכוח בין שני גופים:\n"
    "`F = GMm / r²`\n"
    "מהירות מסלולית במעגל: `v = √(GM/r)`\n"
    "מהירות מילוט: `v_esc = √(2GM/r)`\n"
    "אנרגיה מסלולית באליפסה: `ε = -GM/(2a)`"
)

# === חידונים ===
quizzes = {
    "law1": [
        ("היכן נמצאת השמש במסלול כוכב לכת?", ["במרכז המעגל", "באחד ממוקדי האליפסה"], 1),
    ],
    "law2": [
        ("מה משתמר בחוק השני?", ["תנע קווי", "תנע זוויתי"], 1),
    ],
    "law3": [
        ("אם המרחק מהשמש מוכפל פי 2, התקופה גדלה פי?", ["2", "2√2"], 1),
    ],
    "gravity": [
        ("מה הנוסחה למהירות מסלולית?", ["√(GM/r)", "GM/r²"], 0),
    ],
}

# === פקודות ===
@dp.message_handler(commands=["start"])
async def send_welcome(message: types.Message):
    await message.answer(
        "שלום, אני יוהנס קפלר 🤓\n"
        "אשמח ללמד אותך על שלושת חוקי קפלר ועל הכבידה!\n"
        "פקודות זמינות:\n"
        "/law1 – חוק ראשון\n"
        "/law2 – חוק שני\n"
        "/law3 – חוק שלישי\n"
        "/gravity – כבידה\n"
        "/quiz – חידון קצר",
        parse_mode="Markdown"
    )

@dp.message_handler(commands=["law1"])
async def law_one(message: types.Message):
    await message.answer(law1, parse_mode="Markdown")

@dp.message_handler(commands=["law2"])
async def law_two(message: types.Message):
    await message.answer(law2, parse_mode="Markdown")

@dp.message_handler(commands=["law3"])
async def law_three(message: types.Message):
    await message.answer(law3, parse_mode="Markdown")

@dp.message_handler(commands=["gravity"])
async def gravity_info(message: types.Message):
    await message.answer(gravity, parse_mode="Markdown")

@dp.message_handler(commands=["quiz"])
async def start_quiz(message: types.Message):
    keyboard = types.ReplyKeyboardMarkup(resize_keyboard=True)
    for key in quizzes.keys():
        keyboard.add(f"חידון {key}")
    await message.answer("בחר נושא לחידון:", reply_markup=keyboard)

@dp.message_handler(lambda m: m.text.startswith("חידון"))
async def quiz_handler(message: types.Message):
    key = message.text.replace("חידון ", "")
    if key in quizzes:
        q, opts, ans = quizzes[key][0]
        keyboard = types.ReplyKeyboardMarkup(resize_keyboard=True)
        for o in opts:
            keyboard.add(o)
        await message.answer(q, reply_markup=keyboard)
        dp.current_quiz = (ans, key)
    else:
        await message.answer("לא מצאתי חידון כזה.")

@dp.message_handler()
async def check_quiz_answer(message: types.Message):
    if hasattr(dp, "current_quiz"):
        ans, key = dp.current_quiz
        correct_opt = quizzes[key][0][1][ans]
        if message.text == correct_opt:
            await message.answer("✅ תשובה נכונה!", reply_markup=types.ReplyKeyboardRemove())
        else:
            await message.answer(f"❌ לא מדויק. התשובה הנכונה היא: {correct_opt}", reply_markup=types.ReplyKeyboardRemove())
        del dp.current_quiz
    else:
        await message.answer("אני קפלר. נסה לשאול אותי על אחד החוקים או על כבידה.")

if __name__ == "__main__":
    executor.start_polling(dp, skip_updates=True)
