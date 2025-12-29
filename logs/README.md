# Logs Directory

This directory is for structured JSON logs.
- **User Activity Logs**: Track user actions and behaviors
- **System Logs**: Application events, errors, and debugging information

## Important Notes
- This directory is tracked in Git, but all `.log`, `.json` log files are ignored via `.gitignore`
- Implement log rotation to prevent disk overflow
- Use structured JSON format for all logs
- Follow logging best practices defined in Development Principles

## Log Format Example

```json
{
  "timestamp": "2025-12-29T20:00:00Z",
  "level": "INFO",
  "source": "trading_bot.strategy",
  "message": "Trade executed successfully",
  "context": {
    "user_id": "user123",
    "request_id": "req-abc-123",
    "trade_id": "trade-xyz-789"
  },
  "version": "1.0.0"
}
```

See [Development Principles - Logging](../.agent/rules/development-principles.md#3-architecture) for details.
