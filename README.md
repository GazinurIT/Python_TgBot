# Python_TgBot
Это телеграм бот на языке Python. 


import asyncio
import datetime
import aiohttp
from aiogram import Bot, Dispatcher, types
from aiogram.filters import Command

API_TOKEN = '9077285467:AAH6_q22HUndezxz5IEc2zpYTQvvY8X1_WE'

bot = Bot(token=API_TOKEN)
dp = Dispatcher()

schedule = {
    0: "📅 *Понедельник:*\n1. Физкультура \n2. Экономика отрасли (ауд. 405)",
    1: "📅 *Вторник:*\n1. Инструм. ср-ва (ауд. 217)\n2. — (окно)\n3. Тех.разраб. ПО (ауд. 215)\n4. БЖД (ауд. 309)",
    2: "📅 *Среда:*\n1. Тех.разраб. ПО (ауд. 215)\n2. Внедрение и поддерж. (ауд. 201)\n3. — (окно)\n4. Тех.разраб. ПО (ауд. 215)",
    3: "📅 *Четверг:*\n1. Проект и разраб ИС (ауд. 215)\n2. БКД (ауд. 309)\n3. — (окно)\n4. Эконом отрасли (ауд. 405)",
    4: "📅 *Пятница:*\n1. Обесп качества (ауд. 201)\n2. Инструм.ср-ва (ауд. 217)",
    5: "📅 *Суббота:*\nВыходной! 🎉",
    6: "📅 *Воскресенье:*\nВыходной! 🎉"
}

@dp.message(Command("start"))
async def start_handler(message: types.Message):
    keyboard = types.ReplyKeyboardMarkup(
        keyboard=[
            [types.KeyboardButton(text="Расписание на сегодня")],
            [types.KeyboardButton(text="Расписание на завтра")],
            [types.KeyboardButton(text="Помощь")],
            [types.KeyboardButton(text="Info")],
            [types.KeyboardButton(text="Погода")]
        ],
        resize_keyboard=True
    )
    await message.answer("Привет! Я бот-помощник группы ИСИП-24/2. Выбери действие на клавиатуре ниже:", reply_markup=keyboard)

@dp.message(lambda message: message.text == "Расписание на сегодня")
async def today_handler(message: types.Message):
    today = datetime.datetime.now().weekday() 
    await message.answer(schedule[today], parse_mode="Markdown")

@dp.message(lambda message: message.text == "Расписание на завтра")
async def tomorrow_handler(message: types.Message):
    tomorrow = (datetime.datetime.now().weekday() + 1) % 7 
    await message.answer(schedule[tomorrow], parse_mode="Markdown")

@dp.message(lambda message: message.text == "Погода")
async def weather_menu(message: types.Message):

    inline_kb = types.InlineKeyboardMarkup(
        inline_keyboard=[
            [types.InlineKeyboardButton(text="📍 Москва", callback_data="weather_moscow")],
            [types.InlineKeyboardButton(text="📍 Тюмень", callback_data="weather_tyumen")],
            [types.InlineKeyboardButton(text="📍 Санкт-Петербург", callback_data="weather_spb")]
        ]
    )
    await message.answer("Выбери город, чтобы узнать погоду:", reply_markup=inline_kb)


@dp.callback_query(lambda c: c.data.startswith('weather_'))
async def process_weather_callback(callback: types.CallbackQuery):
    city = callback.data.split('_')[1] 
    

    coords = {
        "moscow": (55.75, 37.61),
        "tyumen": (57.15, 65.53),
        "spb": (59.93, 30.33)
    }
    
    lat, lon = coords[city]
    
    
    url = f"https://api.open-meteo.com/v1/forecast?latitude={lat}&longitude={lon}&current_weather=true"
    
    async with aiohttp.ClientSession() as session:
        async with session.get(url) as response:
            if response.status == 200:
                data = await response.json()
                temp = data['current_weather']['temperature']
                wind = data['current_weather']['windspeed']
                
                # Красивое название города для ответа
                city_name = {"moscow": "Москве", "tyumen": "Тюмени", "spb": "Санкт-Петербурге"}[city]
                
                await callback.message.edit_text(f"🌡 В {city_name} сейчас {temp}°C.\n💨 Скорость ветра: {wind} км/ч.")
            else:
                await callback.message.edit_text("Ошибка при получении погоды.")
    
    await callback.answer()




@dp.message(lambda message: message.text == "Info")
async def info(message: types.Message):
    await message.answer(f"Этот бот создан, чтобы узнать расписание на ближайшие дни. Твое имя: {message.from_user.first_name}, твой айди: {message.from_user.id}")
    

@dp.message(lambda message: message.text == "Помощь")
async def help_handler(message: types.Message):
    await message.answer("Нажми на кнопки, чтобы узнать информацию.")

# Запуск бота
async def main():
    print("Бот запущен! Иди в телеграм и пиши ему.")
    await dp.start_polling(bot)

if __name__ == '__main__':
    asyncio.run(main())
