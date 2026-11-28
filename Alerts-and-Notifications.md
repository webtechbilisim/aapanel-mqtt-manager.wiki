# Alerts & Notifications

- "Device X has been offline for 10 minutes" delivered through aaPanel's own channels (email, Telegram, …), a webhook, or a Telegram bot.
- Triggered by broker connection events + Last Will messages.
- Rule action `alert` supports cooldown to avoid spam.

## Notes

Panel notification channel signatures (`public.init_msg`, `send_msg`, `push_data`) vary between aaPanel versions — verify with "Send test alert".