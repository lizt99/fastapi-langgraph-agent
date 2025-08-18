# TradingView API Documentation

This document contains the API documentation for TradingView integration.

## Endpoints

### Alerts
- `POST /api/v1/tradingview/alerts` - Create new alert
- `GET /api/v1/tradingview/alerts` - List alerts
- `GET /api/v1/tradingview/alerts/{id}` - Get alert details
- `PUT /api/v1/tradingview/alerts/{id}` - Update alert
- `DELETE /api/v1/tradingview/alerts/{id}` - Delete alert

### Strategies
- `POST /api/v1/tradingview/strategies` - Create new strategy
- `GET /api/v1/tradingview/strategies` - List strategies
- `GET /api/v1/tradingview/strategies/{id}` - Get strategy details
- `PUT /api/v1/tradingview/strategies/{id}` - Update strategy
- `DELETE /api/v1/tradingview/strategies/{id}` - Delete strategy

### Signals
- `POST /api/v1/tradingview/signals` - Process signal
- `GET /api/v1/tradingview/signals` - List signals
- `GET /api/v1/tradingview/signals/{id}` - Get signal details

### Webhooks
- `POST /api/v1/tradingview/webhooks` - Handle webhook
