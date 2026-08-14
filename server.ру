import os
from aiohttp import web
from aiogram import Bot, Dispatcher
from aiogram.types import LabeledPrice, Message
from aiogram.filters import Command

BOT_TOKEN = os.getenv("BOT_TOKEN")

bot = Bot(token=BOT_TOKEN)
dp = Dispatcher()


@dp.message(Command("start"))
async def start(message: Message):
    await message.answer(
        "🛍️ Roblox Shop\n\n"
        "Бот работает!\n"
        "Используй /buy для тестового счёта Stars."
    )


@dp.message(Command("buy"))
async def buy(message: Message):
    prices = [
        LabeledPrice(label="Тестовый товар", amount=10)
    ]

    await bot.send_invoice(
        chat_id=message.chat.id,
        title="Тестовый товар",
        description="Тестовая покупка за Telegram Stars",
        payload="test_item_001",
        currency="XTR",
        prices=prices
    )


@dp.pre_checkout_query()
async def pre_checkout(query):
    await query.answer(ok=True)


@dp.message(lambda message: message.successful_payment is not None)
async def successful_payment(message: Message):
    await message.answer(
        "✅ Оплата получена!\n"
        "Заказ успешно оплачен."
    )


async def health(request):
    return web.Response(text="Roblox Shop server is running!")


async def main():
    app = web.Application()
    app.router.add_get("/", health)

    runner = web.AppRunner(app)
    await runner.setup()

    port = int(os.getenv("PORT", "8080"))

    site = web.TCPSite(runner, "0.0.0.0", port)
    await site.start()

    await dp.start_polling(bot)


if __name__ == "__main__":
    import asyncio
    asyncio.run(main())
