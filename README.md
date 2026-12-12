# CoinClaimer
# meta developer: @tteox4
# scope: heroku_only

import logging
from .. import loader, utils

logger = logging.getLogger(__name__)

CHANNEL_ID = -1002268467212
BUTTON_TEXT = "Забрать коины"


@loader.tds
class CoinClaimerMod(loader.Module):
    """Автоматически нажимает кнопку «Забрать коины» в NomadHostChannel"""

    strings = {
        "name": "CoinClaimer",
        "on": "✅ Автоклик включён",
        "off": "⛔ Автоклик выключен",
        "clicked": "💰 Кнопка нажата (msg {})",
    }

    async def client_ready(self, client, db):
        self._client = client
        self._db = db
        self._clicked = set()
        try:
            await client.get_entity(CHANNEL_ID)
        except Exception:
            logger.warning("Не удалось получить канал — убедись, что ты подписан")

    @property
    def enabled(self):
        return self._db.get(self.strings["name"], "enabled", True)

    async def _try_click(self, message):
        if not message or not message.reply_markup:
            return
        if message.id in self._clicked:
            return
        for row in message.reply_markup.rows:
            for button in row.buttons:
                text = getattr(button, "text", "") or ""
                if BUTTON_TEXT.lower() in text.lower():
                    self._clicked.add(message.id)
                    try:
                        await message.click(text=text)
                        logger.info(self.strings["clicked"].format(message.id))
                    except Exception as e:
                        self._clicked.discard(message.id)
                        logger.error(f"Ошибка клика: {e}")
                    return

    @loader.watcher(only_channels=True)
    async def watcher(self, message):
        if not self.enabled:
            return
        if utils.get_chat_id(message) != CHANNEL_ID:
            return
        await self._try_click(message)

    @loader.loop(interval=1, autostart=True)
    async def poll(self):
        if not self.enabled:
            return
        try:
            messages = await self._client.get_messages(CHANNEL_ID, limit=3)
            for msg in messages:
                await self._try_click(msg)
        except Exception as e:
            logger.debug(f"poll error: {e}")

    @loader.command()
    async def coinclaim(self, message):
        """Включить/выключить автоклик"""
        new = not self.enabled
        self._db.set(self.strings["name"], "enabled", new)
        await utils.answer(message, self.strings["on"] if new else self.strings["off"])
