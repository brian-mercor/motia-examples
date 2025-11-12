# Feature Prompts for Finance Agent

This document contains 5 well-crafted prompts for new features to add to the finance-agent example.

---

## Prompt 1: Portfolio Tracker & Rebalancing Advisor

```
You are a proficient TypeScript developer who is well-versed in Motia event-driven workflows, financial APIs, and data persistence. You will be working on finance-agent to create a "Portfolio Tracker & Rebalancing Advisor" that monitors investment portfolios and provides intelligent rebalancing recommendations. Your assignment is to design and research, then develop a solid plan after that.

IMPORTANT: Never run interactive applications. Do not output model names. Unit test with mock portfolio data or test scripts. Never run git commands. Code only.

Background: I manage multiple investment portfolios totaling $500K across different accounts. I cannot easily track overall asset allocation, detect drift from target allocations, or understand when rebalancing is needed. I need automated portfolio tracking, allocation analysis, and rebalancing recommendations integrated into the finance-agent without third-party portfolio management software.



This is what you have to build:

1. Portfolio management API with CRUD operations. Develop endpoints: POST /portfolio (create portfolio with name, target allocations), GET /portfolio/:id (retrieve portfolio details), PUT /portfolio/:id/holdings (update holdings), DELETE /portfolio/:id (remove portfolio). Each portfolio stores: name, target_allocation (JSON: {stocks: 60, bonds: 30, cash: 10}), holdings array (symbol, quantity, purchase_price, purchase_date). Validate allocations sum to 100%. Use StateService for persistence. Return portfolio_id on creation.

2. Real-time portfolio valuation engine. Create PortfolioValuationService that fetches current prices for all holdings via FinanceDataService. Calculate: current_value per holding (quantity × current_price), total_portfolio_value, unrealized_gains (current_value - cost_basis), gain_percentage. Compute current_allocation percentages across asset classes (stocks, bonds, ETFs, cash). Emit 'portfolio.valuation.completed' event with full valuation data. Cache prices for 5 minutes to reduce API calls.

3. Intelligent rebalancing advisor with actionable recommendations. Create RebalancingAnalyzerStep that subscribes to 'portfolio.valuation.completed'. Calculate allocation_drift (current_allocation - target_allocation per asset class). Generate recommendations when drift exceeds 5%: "Sell $X of AAPL to reduce stocks allocation", "Buy $Y of AGG to increase bonds allocation". Consider: transaction costs ($6.95 per trade), tax implications (flag short-term vs long-term gains), minimum trade amounts ($100). Display priority score: abs(drift) × portfolio_value. Emit 'rebalancing.analysis.completed' with recommendations array.

4. Portfolio performance dashboard API. Create GET /portfolio/:id/performance endpoint that returns: time_series data (daily values last 30 days), cumulative_return percentage, volatility (standard deviation), sharpe_ratio calculation, best_day and worst_day performance, asset_allocation_chart data. Compare against benchmark (S&P 500 via ^GSPC). Calculate alpha and beta metrics. Store historical snapshots in state with timestamp keys: portfolio:{id}:snapshot:{date}.

5. Multi-portfolio comparison and alerts. Develop GET /portfolios/compare endpoint accepting array of portfolio_ids. Generate comparison table: total_value, ytd_return, risk_score (volatility-based), allocation_drift, rebalancing_urgency. Create AlertService that checks portfolios hourly: trigger alerts when drift > 10%, holdings drop > 15% intraday, portfolio value crosses user-defined thresholds. Emit 'portfolio.alert.triggered' events. Store alert preferences in config: {portfolio_id, alert_types: ['drift', 'drop', 'threshold'], notification_method: 'api'}.



Here are points to remember:

- Use Motia's event system. Create steps in steps/ directory. Emit events: portfolio.created, portfolio.updated, valuation.completed, rebalancing.needed, alert.triggered. Subscribe appropriately. Use ApiRouteConfig for REST endpoints, EventConfig for event handlers.

- Extend ServiceFactory pattern. Create PortfolioService.ts, PortfolioValuationService.ts, RebalancingAnalyzerService.ts, AlertService.ts in services/ directory. Use dependency injection via ServiceFactory.getService(). Import existing FinanceDataService for price data.

- State management with Motia StateService. Store portfolios: state.portfolio:{id} = {name, target, holdings}. Store valuations: state.valuation:{id}:{timestamp}. Store alerts: state.alerts:{portfolio_id}. Use stateService.get() and stateService.set(). Handle race conditions with proper async/await.

- Financial calculations accuracy. Use precise decimal arithmetic (avoid floating point errors). For percentages: (value / total) × 100. For returns: ((current - initial) / initial) × 100. For volatility: standard deviation of returns. For Sharpe ratio: (portfolio_return - risk_free_rate) / portfolio_volatility. Use risk_free_rate = 0.05 (5%).

- Validation and error handling. Validate portfolio inputs: allocations sum to 100%, holdings have valid symbols, quantities > 0. Try/catch all API calls to external services. Return meaningful errors: {error: 'Invalid portfolio', details: 'Allocations must sum to 100%'}. Handle missing price data gracefully.

- Testing requirements. Unit test each service method with mock data. Test portfolio with holdings: [{symbol: 'AAPL', quantity: 10, purchase_price: 150}, {symbol: 'BND', quantity: 50, purchase_price: 80}]. Mock FinanceDataService responses. Test rebalancing logic with various drift scenarios (0%, 5%, 15%). Test performance calculations with sample time series. Create test/portfolio.test.ts.

- Integration with existing finance-agent. Extend motia-workbench.json with new steps. Reuse OpenAIService for generating natural language summaries of recommendations. Reuse StateService patterns. Add new environment variables to .env.example: REBALANCE_THRESHOLD=5, ALERT_CHECK_INTERVAL=3600000. Document new endpoints in README.md.



Begin with a simple design. List all new files needed in steps/ and services/ directories. Describe the data structures for portfolios, holdings, and valuations. Explain how the event flow works from portfolio creation through valuation to rebalancing recommendations. Explain integration points with existing FinanceDataService and StateService. Do not output any code until I say "continue."
```

---

## Prompt 2: Real-time Stock Alert System with Technical Indicators

```
You are a proficient TypeScript developer experienced with Motia workflows, real-time data streaming, technical analysis, and event-driven architectures. You will be working on finance-agent to create a "Real-time Stock Alert System with Technical Indicators" that monitors stocks and triggers alerts based on price movements and technical signals. Your assignment is to design and research, then develop a solid plan after that.

IMPORTANT: Never run interactive applications. Do not output model names. Unit test with mock market data or test scripts. Never run git commands. Code only.

Background: I actively trade 20+ stocks and cannot monitor them constantly throughout the trading day. I miss critical price movements, breakouts, and technical indicator signals. I need automated real-time monitoring with customizable alerts for price changes, moving averages, RSI, MACD, and volume spikes integrated into finance-agent without manual chart watching.



This is what you have to build:

1. Alert configuration API with flexible rule system. Develop POST /alerts endpoint accepting: {symbol, alert_type: ['price', 'percent_change', 'sma_cross', 'rsi', 'macd', 'volume'], condition: ['above', 'below', 'crosses_above', 'crosses_below'], threshold: number, timeframe: ['1m', '5m', '15m', '1h', '1d'], enabled: true}. Support multiple alerts per symbol. Validate inputs: symbol exists, threshold reasonable, timeframe valid. Store in state: alerts:{user}:{alert_id}. Return alert_id. Create GET /alerts (list all), PUT /alerts/:id (update), DELETE /alerts/:id (remove).

2. Technical indicator calculation engine. Create TechnicalIndicatorService with methods: calculateSMA(prices: number[], period: number), calculateEMA(prices: number[], period: number), calculateRSI(prices: number[], period: 14), calculateMACD(prices: number[]), calculateBollingerBands(prices: number[], period: 20, stdDev: 2). Use proper formulas: RSI = 100 - (100 / (1 + RS)), MACD = EMA(12) - EMA(26), Signal = EMA(MACD, 9). Store historical price data for calculations: state.price_history:{symbol} = [{timestamp, open, high, low, close, volume}]. Maintain sliding window of 200 data points per symbol.

3. Real-time market data polling service. Create MarketDataPollingService that fetches latest prices every 60 seconds for all watched symbols (symbols from active alerts). Use FinanceDataService for price data. On each poll: update price_history, calculate technical indicators, check alert conditions, emit 'market.data.updated' event. Implement exponential backoff for API failures. Use in-memory cache to deduplicate symbols across alerts. Log: "Polling 15 symbols: AAPL, MSFT, GOOGL...".

4. Alert evaluation and trigger engine. Create AlertEvaluationStep subscribing to 'market.data.updated'. For each alert: evaluate condition against current data. Price alerts: current_price vs threshold. Percent change: ((current - open) / open) × 100 vs threshold. SMA cross: compare price[0] vs SMA and price[-1] vs SMA to detect crossover. RSI: check if rsi > 70 (overbought) or rsi < 30 (oversold). MACD: detect MACD line crossing signal line. Volume: compare current_volume vs average_volume × threshold. When triggered: emit 'alert.triggered' event, mark alert as triggered in state to prevent duplicate alerts within cooldown period (30 minutes).

5. Alert notification and history system. Create AlertNotificationStep subscribing to 'alert.triggered'. Format alert message: "🚨 AAPL Alert: Price crossed above $175.00 (current: $175.23, +2.3% today)". For technical alerts: "📊 MSFT Alert: RSI entered oversold territory (RSI: 28.5)". Store in state.alert_history:{symbol}:{timestamp} = {alert_type, condition, threshold, actual_value, message}. Create GET /alerts/history endpoint with filters: symbol, date_range, alert_type. Create GET /alerts/triggered endpoint returning last 24 hours of triggered alerts. Provide summary stats: total_alerts, most_active_symbol, alert_accuracy (if user provides outcome feedback).



Here are points to remember:

- Use Motia event-driven architecture. Create steps/alert-config-api.step.ts, steps/market-data-polling.step.ts, steps/alert-evaluation.step.ts, steps/alert-notification.step.ts. Emit events: alert.created, market.data.updated, alert.triggered, alert.cooldown.reset. Use setInterval in MarketDataPollingService for polling (store interval ID for cleanup).

- Service layer separation. Create services/TechnicalIndicatorService.ts with pure calculation functions (no side effects). Create services/MarketDataPollingService.ts with start(), stop(), addSymbol(symbol), removeSymbol(symbol) methods. Create services/AlertEvaluationService.ts with evaluateAlert(alert, marketData) returning boolean. Follow single responsibility principle.

- Efficient data structures and caching. Use Map<symbol, PriceData[]> for price history. Use Set<symbol> for watched symbols (no duplicates). Implement LRU cache for technical indicators (max 100 entries). Calculate indicators only when new data arrives, not on every alert check. Use typed interfaces: PriceData {timestamp, ohlcv}, Alert {id, symbol, type, condition, threshold}.

- Time-based operations. Use Date.now() for timestamps. For timeframe calculations: 1m = 60000ms, 5m = 300000ms, 1h = 3600000ms, 1d = 86400000ms. For cooldown: store last_triggered timestamp, check if Date.now() - last_triggered > cooldown_period. For history queries: filter by timestamp >= start_date && timestamp <= end_date.

- Production-ready error handling. Wrap all external API calls in try/catch. On FinanceDataService failure: log error, continue to next symbol, emit 'market.data.error' event. On calculation error (insufficient data): log warning, skip indicator calculation. On state write failure: log critical error, queue retry. Return 400 for invalid alert configs, 404 for missing alerts, 500 for server errors. Include error messages: {error: 'Alert not found', alert_id: 'xxx'}.

- Testing with time-series data. Create test data: mock price series with clear patterns (uptrend, downtrend, consolidation). Test SMA cross: prices that cross above/below SMA(20). Test RSI: prices that create overbought/oversold conditions. Test MACD: prices that generate crossover signals. Mock Date.now() for time-based tests. Test cooldown mechanism with sequential alerts. Create test/technical-indicators.test.ts, test/alert-evaluation.test.ts.

- Performance and scalability. Limit max alerts per user: 50. Limit max symbols monitored: 100. Batch API calls: fetch multiple symbols in single request if supported. Use Promise.all() for parallel processing. Consider memory usage: if price_history exceeds 200 points, remove oldest. Implement circuit breaker: pause polling if consecutive failures > 5. Add metrics: alerts_evaluated_per_second, average_evaluation_time_ms.



Begin with a simple design. List all files and their responsibilities. Describe the data flow: alert creation → market data polling → indicator calculation → condition evaluation → alert triggering → notification. Explain the technical indicator formulas and how they detect trading signals. Explain how to prevent alert spam with cooldowns and deduplication. Do not output any code until I say "continue."
```

---

## Prompt 3: Sentiment Analysis Dashboard with News Aggregation

```
You are a proficient TypeScript developer experienced with Motia workflows, NLP/sentiment analysis, web scraping, and data aggregation. You will be working on finance-agent to create a "Sentiment Analysis Dashboard with News Aggregation" that analyzes market sentiment from news articles, social media, and analyst reports. Your assignment is to design and research, then develop a solid plan after that.

IMPORTANT: Never run interactive applications. Do not output model names. Unit test with mock news data or test scripts. Never run git commands. Code only.

Background: I invest based on both fundamentals and market sentiment but cannot manually track news sentiment across dozens of stocks. I miss important sentiment shifts that precede price movements. Current finance-agent fetches news but doesn't analyze sentiment. I need automated sentiment analysis, sentiment trend tracking, and sentiment-based alerts integrated into the existing workflow.



This is what you have to build:

1. Multi-source news aggregation pipeline. Extend WebSearchService to aggregate news from: SerperDev news API, Alpha Vantage news sentiment endpoint, and public RSS feeds (Yahoo Finance, CNBC, Bloomberg). Create NewsAggregationStep subscribing to 'query.received' or 'symbol.added'. For each source: fetch recent articles (last 7 days), deduplicate by URL and title similarity (Levenshtein distance > 0.9), normalize to common format: {title, url, source, published_date, snippet}. Store in state.news:{symbol}:{timestamp}. Implement rate limiting: max 10 requests per minute per source. Emit 'news.aggregation.completed' with article count and sources used.

2. AI-powered sentiment analysis engine. Create SentimentAnalysisService using OpenAI API. For each article: send prompt "Analyze financial sentiment of this news: [title + snippet]. Return JSON: {sentiment: 'positive'|'neutral'|'negative', score: -1.0 to 1.0, reasoning: string, key_topics: string[]}". Process articles in batches of 5 to optimize API usage. Calculate aggregate_sentiment per symbol: weighted average of scores (recent articles weighted higher: weight = 1 / (days_old + 1)). Store individual analyses: state.sentiment:{symbol}:{article_id} = {sentiment, score, reasoning}. Store aggregate: state.sentiment_aggregate:{symbol} = {score, sentiment, article_count, last_updated}.

3. Sentiment trend tracking and visualization data. Create SentimentTrendService that maintains historical sentiment scores. Store daily snapshots: state.sentiment_history:{symbol}:{date} = {score, article_count, top_topics}. Calculate metrics: sentiment_momentum (score_today - score_7d_ago), volatility (standard deviation of last 14 days), trend_direction ('improving'|'stable'|'declining'). Generate time-series data for charting: [{date, sentiment_score, article_count}] for last 30 days. Detect sentiment_shift events: when score changes > 0.3 in 24 hours or crosses 0 (neutral threshold). Emit 'sentiment.shift.detected' with magnitude and direction.

4. Sentiment-based insights and recommendations API. Create GET /sentiment/:symbol endpoint returning: current_sentiment {score, label, confidence}, trend {momentum, direction, volatility}, recent_articles [{title, url, sentiment, key_topics}], comparison_to_market {symbol_sentiment, market_sentiment, relative_score}. Calculate market_sentiment: average across S&P 500 top 10 holdings. Create POST /sentiment/analyze endpoint accepting {symbols: string[], comparison_mode: 'absolute'|'relative'}. Generate insights: "AAPL sentiment improved 25% this week, primarily driven by product launch coverage. Score: 0.65 (positive). Key topics: iPhone, AI, revenue growth."

5. Sentiment alert system with customizable triggers. Extend existing alert system with sentiment-specific rules. Create alert types: sentiment_threshold (score crosses value), sentiment_change (absolute change in period), sentiment_reversal (positive to negative or vice versa), sentiment_divergence (sentiment positive but price declining). Alert conditions: score > 0.6 (bullish sentiment), score < -0.4 (bearish sentiment), 24h_change > 0.3 (rapid improvement). When triggered: include context - "TSLA sentiment dropped to -0.35 (bearish) from 0.15 (neutral). Based on 12 articles. Top topics: recall, safety concerns, regulatory issues. Recent article: [title from most negative article]."



Here are points to remember:

- Integrate with existing finance-agent architecture. Extend steps/web-search.step.ts or create new steps/news-aggregation.step.ts. Reuse WebSearchService.ts and OpenAIService.ts patterns. Add sentiment data to existing response-coordinator.step.ts output. Extend save-result.step.ts to persist sentiment data. Follow existing event flow: query.received → news.aggregated → sentiment.analyzed → result.saved.

- OpenAI API best practices. Use gpt-4o-mini for cost efficiency (sentiment analysis is straightforward). Set max_tokens: 150 per analysis. Use structured output via JSON mode: response_format: {type: 'json_object'}. Implement exponential backoff for rate limits. Handle API errors gracefully: on failure, return {sentiment: 'neutral', score: 0, reasoning: 'Analysis unavailable'}. Monitor token usage: log total_tokens per batch.

- Sentiment scoring methodology. Use consistent scale: -1.0 (extremely negative) to +1.0 (extremely positive), 0 (neutral). Map to labels: score > 0.5 = 'very positive', 0.2 to 0.5 = 'positive', -0.2 to 0.2 = 'neutral', -0.5 to -0.2 = 'negative', < -0.5 = 'very negative'. For aggregate scores: use weighted average with recency bias. For confidence: consider article_count (more articles = higher confidence, min 5 for 'high' confidence).

- Deduplication and data quality. Remove duplicate articles: normalize titles (lowercase, remove special chars), compare with existing articles using string similarity. Filter out low-quality content: require minimum snippet length (100 chars), exclude press releases (detect phrases: "PR Newswire", "Business Wire"), exclude paywalled content (detect incomplete snippets). Validate dates: ensure published_date within last 30 days, convert to ISO format.

- State management and data retention. Use hierarchical state keys: state.news:{symbol}:{date}:{source}:{article_id}. Implement data lifecycle: keep raw articles for 7 days, keep sentiment analyses for 30 days, keep aggregated daily scores for 365 days. Add cleanup job: DELETE old data beyond retention period. Use state.set() with TTL if supported, otherwise track last_cleanup timestamp and run manual cleanup daily.

- Testing with diverse scenarios. Create test cases: all positive articles (score should be > 0.5), all negative articles (score < -0.5), mixed sentiment (score near 0), rapid sentiment change (test momentum calculation), sentiment divergence (positive news + negative price). Mock OpenAI responses with various sentiment values. Test aggregation with duplicate articles (verify deduplication). Test rate limiting (verify backoff and retries). Create test/sentiment-analysis.test.ts.

- Performance optimization. Cache OpenAI responses: if article already analyzed (match by URL hash), reuse previous result. Batch process: collect 10 symbols worth of articles, analyze in single batch. Parallel processing: use Promise.all() for independent analyses. Implement smart refresh: only re-analyze articles when new articles arrive or every 24 hours. Use streaming for large datasets: yield results as they complete rather than waiting for all.



Begin with a simple design. List all new services and steps needed. Describe the end-to-end flow: news fetching → deduplication → sentiment analysis → aggregation → trend calculation → storage. Explain how sentiment scores are calculated and weighted. Explain integration with OpenAI API including prompt design and response parsing. Explain how this extends the existing finance-agent without breaking current functionality. Do not output any code until I say "continue."
```

---

## Prompt 4: Financial Report Generator with Export Capabilities

```
You are a proficient TypeScript developer experienced with Motia workflows, report generation, data visualization, and document export formats. You will be working on finance-agent to create a "Financial Report Generator with Export Capabilities" that creates comprehensive investment reports in multiple formats (PDF, Excel, JSON). Your assignment is to design and research, then develop a solid plan after that.

IMPORTANT: Never run interactive applications. Do not output model names. Unit test with mock financial data or test scripts. Never run git commands. Code only.

Background: I need to share financial analyses with clients, advisors, and team members but the current finance-agent only returns JSON responses via API. I cannot easily create formatted reports, export to Excel for further analysis, or generate PDF summaries. I need automated report generation with professional formatting, multiple export formats, customizable templates, and scheduled report delivery integrated into finance-agent.



This is what you have to build:

1. Report configuration and template system. Create POST /reports/config endpoint accepting: {name, symbol_list: string[], report_type: ['comprehensive'|'summary'|'comparison'|'performance'], sections: ['overview', 'financial_data', 'technical_analysis', 'news_sentiment', 'recommendations', 'risk_analysis'], date_range: {start, end}, comparison_benchmark: string, branding: {title, logo_url, footer_text}}. Store report configs: state.report_configs:{config_id}. Support template variables: {{symbol}}, {{date}}, {{company_name}}. Create GET /reports/templates (list available templates), GET /reports/templates/:type (get template details). Include default templates for each report_type with pre-defined sections and layouts.

2. Data aggregation and analysis pipeline for reports. Create ReportDataAggregatorService that collects all necessary data: fetch current stock data via FinanceDataService, retrieve historical prices for charts, get sentiment analysis data, fetch AI analysis from OpenAI results, gather news articles, calculate technical indicators, compute performance metrics (returns, volatility, Sharpe ratio). Structure data: {metadata: {generated_date, symbols, date_range}, stock_data: {...}, performance: {...}, sentiment: {...}, technical_indicators: {...}, recommendations: {...}}. Implement parallel data fetching: use Promise.all() to fetch multiple symbols simultaneously. Handle missing data: provide fallback values, add warnings: "Sentiment data unavailable for XYZ".

3. Multi-format export engine with professional formatting. Create ReportExportService with methods: exportToPDF(reportData, template), exportToExcel(reportData), exportToJSON(reportData), exportToCSV(reportData). For PDF: use library like 'pdfkit' or 'puppeteer', include: title page, executive summary, data tables with styling, charts (convert data to base64 images), appendix with methodology. For Excel: use 'exceljs' library, create multiple worksheets: Summary, Stock Data, Performance, Charts (embedded chart objects), Raw Data. Apply formatting: bold headers, colored cells for positive/negative values (green/red), auto-width columns, freeze panes. For JSON/CSV: structure data in normalized format, include metadata header.

4. Report generation API with async processing. Create POST /reports/generate endpoint accepting {config_id, format: ['pdf', 'excel', 'json', 'csv', 'all'], delivery_method: ['download', 'email', 's3']}. Start async processing: emit 'report.generation.started' event, return {job_id, status: 'processing', estimated_time: '60s'}. Create ReportGenerationStep subscribing to 'report.generation.started': aggregate data → apply template → generate exports → store results → emit 'report.generation.completed'. Store generated reports: state.reports:{job_id} = {status, format, url, size, generated_at, expires_at}. Create GET /reports/:job_id endpoint to check status and retrieve download URL. Implement polling mechanism: status values ['queued', 'processing', 'completed', 'failed'].

5. Scheduled reports and automated delivery. Create POST /reports/schedule endpoint accepting: {config_id, frequency: ['daily', 'weekly', 'monthly'], delivery_time: 'HH:MM', recipients: string[], format: string}. Store schedules: state.report_schedules:{schedule_id}. Create ReportSchedulerService that checks schedules every hour: if Date.now() matches schedule_time, trigger report generation. Create ReportDeliveryStep subscribing to 'report.generation.completed': if delivery_method = 'email', send via email service (integrate with Nodemailer or SendGrid), if 's3', upload to S3 bucket. Include email template: "Your [report_type] report for [symbols] is ready. Generated: [timestamp]. [Download Link]. Report expires in 7 days." Track delivery status: state.report_deliveries:{delivery_id} = {job_id, method, status, delivered_at}.



Here are points to remember:

- Motia workflow integration. Create steps/report-config-api.step.ts, steps/report-generation.step.ts, steps/report-delivery.step.ts. Emit events: report.configured, report.generation.started, report.generation.completed, report.delivery.succeeded. Use ApiRouteConfig for REST endpoints. Use event-driven async processing for long-running report generation (don't block API response).

- Service architecture and dependencies. Create services/ReportDataAggregatorService.ts (collects all data), services/ReportExportService.ts (handles format conversion), services/ReportSchedulerService.ts (manages scheduled jobs), services/ReportDeliveryService.ts (handles distribution). Inject dependencies: ReportDataAggregatorService needs FinanceDataService, SentimentAnalysisService, TechnicalIndicatorService. Use ServiceFactory pattern for instantiation. Keep services decoupled: ReportExportService should only handle formatting, not data fetching.

- PDF generation best practices. If using pdfkit: create document = new PDFDocument(), use doc.pipe(fs.createWriteStream()), add sections with doc.text(), style with fontSize, font, fillColor. Include page numbers: use doc.on('pageAdded'). If using puppeteer: generate HTML first, use page.goto(`data:text/html,${html}`), page.pdf({format: 'A4', printBackground: true}). Include charts: convert chart data to Chart.js or use quickchart.io API to generate chart images, embed in PDF. Handle large datasets: implement pagination, add "Table continues..." footer.

- Excel generation with exceljs. Create workbook: const workbook = new ExcelJS.Workbook(). Add worksheet: const sheet = workbook.addWorksheet('Summary'). Style headers: sheet.getRow(1).font = {bold: true, color: {argb: 'FFFFFF'}}, fill = {type: 'pattern', pattern: 'solid', fgColor: {argb: '4472C4'}}. Add data: sheet.addRow([data]). Format cells: number formats (0.00%), alignment (center, right), borders. Add charts: create chartsheet, use sheet.addChart(). Conditional formatting: sheet.addConditionalFormatting({ref: 'B2:B100', rules: [{type: 'cellIs', operator: 'greaterThan', formulae: [0], style: {fill: {type: 'pattern', pattern: 'solid', fgColor: {argb: 'C6EFCE'}}}}]}). Generate buffer: await workbook.xlsx.writeBuffer().

- Data visualization for reports. For time-series charts (price history, sentiment trends): use line charts with date on x-axis, multiple series support. For composition (portfolio allocation): use pie or donut charts. For comparison (stock performance): use grouped bar charts. Generate chart images: use chart-generation library or external API (quickchart.io: `https://quickchart.io/chart?c={chart_config}`). Include in reports: embed as base64 or include URLs. Make charts professional: use consistent color scheme, include legends, label axes clearly, add gridlines, format numbers (currency, percentages).

- Testing report generation. Mock all data aggregation: provide sample stock data, sentiment scores, technical indicators. Test each export format independently: generate PDF, verify file size > 0, verify PDF valid (use pdf-parse to extract text), check for expected content. Generate Excel, load with exceljs, verify worksheets exist, verify data accuracy. Test templates: ensure variables replaced correctly ({{symbol}} → 'AAPL'). Test error scenarios: missing data, invalid template, export failure. Mock file system operations. Create test/report-generation.test.ts, test/report-export.test.ts.

- Storage and lifecycle management. Store generated reports in state or file system: use state.reports:{job_id} for metadata, save files to ./reports/{job_id}.{format}. Implement expiration: set expires_at = Date.now() + (7 * 24 * 60 * 60 * 1000) (7 days). Create cleanup job: run daily, delete expired reports. For large files (> 10MB): consider external storage (S3). Generate signed URLs for secure downloads: include token in URL, validate on retrieval. Track storage usage: log total_reports_generated, total_storage_used_mb, average_report_size.

- Customization and branding. Support custom branding: if branding.logo_url provided, fetch image and include in PDF header, Excel first sheet. Allow custom color schemes: primary_color, secondary_color (apply to charts and tables). Support custom footer: "Report generated by [Company Name] using Finance Agent. Data as of [date]. For informational purposes only." Allow section ordering: users specify sections array in preferred order. Create style presets: 'professional' (blues, formal), 'modern' (vibrant, sans-serif), 'minimal' (grayscale, clean).



Begin with a simple design. List all services, steps, and new dependencies (npm packages needed for PDF, Excel generation). Describe the complete report generation flow: config creation → data aggregation → template application → format conversion → storage → delivery. Explain the structure of each export format (PDF sections, Excel worksheets, JSON schema). Explain how to make reports professional and presentation-ready. Explain integration with existing finance-agent data sources. Do not output any code until I say "continue."
```

---

## Prompt 5: Options Chain Analyzer with Strategy Recommendations

```
You are a proficient TypeScript developer experienced with Motia workflows, options trading, financial mathematics, and complex data analysis. You will be working on finance-agent to create an "Options Chain Analyzer with Strategy Recommendations" that analyzes options data and recommends optimal strategies. Your assignment is to design and research, then develop a solid plan after that.

IMPORTANT: Never run interactive applications. Do not output model names. Unit test with mock options data or test scripts. Never run git commands. Code only.

Background: I trade options but struggle to identify optimal strike prices, expiration dates, and strategies across 20+ underlying stocks. Manual analysis of options chains is time-consuming and error-prone. I miss opportunities for covered calls, protective puts, spreads, and straddles. I need automated options chain analysis, strategy recommendation, profit/loss calculation, and risk assessment integrated into finance-agent.



This is what you have to build:

1. Options chain data retrieval and parsing. Create OptionsDataService extending finance-agent's data services. Fetch options chains from Yahoo Finance API: yahooFinance.options(symbol, {date: expiration_date}). For each symbol, retrieve all expiration dates, then fetch call and put chains for each expiration. Parse options data: extract {contract_symbol, strike, expiration, last_price, bid, ask, volume, open_interest, implied_volatility, in_the_money, greeks: {delta, gamma, theta, vega}}. Create POST /options/chain endpoint accepting {symbol, expiration_filter: ['weekly', 'monthly', 'quarterly', 'all']}. Store in state.options_chain:{symbol}:{expiration} = {calls: [...], puts: [...]}. Emit 'options.chain.retrieved'.

2. Options strategy identification and recommendation engine. Create OptionsStrategyService with methods for each strategy: analyzeCoveredCall(symbol, stockPrice, options), analyzeProtectivePut(symbol, stockPrice, options), analyzeBullCallSpread(options), analyzeBearPutSpread(options), analyzeIronCondor(options), analyzeStraddle(options). For covered call: find calls where strike > current_price × 1.05, calculate premium_yield = (call_premium / stock_price) × 100, annualized_return accounting for expiration. Rank by premium_yield. For spreads: find optimal strike combinations maximizing profit/risk ratio. Return top 3 recommendations per strategy with rationale.

3. Profit/Loss calculator and risk analysis. Create OptionsCalculatorService with calculatePL(strategy, entryPrices, exitScenarios) method. For each strategy: calculate breakeven_points, max_profit, max_loss, risk_reward_ratio. Generate P/L curves: for price range (current_price × 0.7 to current_price × 1.3), calculate profit at each price point. For multi-leg strategies: account for all legs (long call + short call for spread). Time decay impact: calculate P/L at different days to expiration (0, 7, 14, 30 days). Probability analysis: using IV and delta, estimate probability of profit. Return: {strategy, max_profit, max_loss, breakeven, probability_profit, pl_curve: [{underlying_price, profit}]}.

4. Options analytics and metrics dashboard. Create GET /options/analytics/:symbol endpoint returning: iv_rank (current IV percentile vs 52-week range), iv_skew (call IV vs put IV, indicates sentiment), put_call_ratio (put volume / call volume, > 1 = bearish), unusual_activity [{contract, volume_vs_oi, premium_total, sentiment}] (volume > 5× average open_interest). Historical IV: fetch daily IV for 90 days, calculate IV_percentile, identify high_iv_days (IV > 80th percentile, good for selling premium) and low_iv_days (IV < 20th percentile, good for buying options). Generate insights: "AAPL IV rank at 72% (high) - favorable for credit spreads and covered calls."

5. Options strategy execution recommendations with entry/exit. Create OptionsTradeRecommendationStep that combines data: current stock price, options chain, IV analytics, sentiment data, technical indicators. Generate specific trade recommendations: {strategy: 'Covered Call', underlying: 'AAPL', action: 'BUY 100 shares + SELL 1 call', strikes: [175], expirations: ['2024-01-19'], entry_prices: {stock: 172.50, call_premium: 3.20}, max_profit: 580, max_loss: unlimited, probability_profit: 68%, rationale: 'Stock trading near support, IV at 70% (high premium), technical indicators neutral', risk_level: 'medium', capital_required: 17250}. Include exit conditions: "Close if stock drops below $165 (stop loss) or if profit reaches 50% of max profit (take profit early)."



Here are points to remember:

- Extend finance-agent architecture seamlessly. Create steps/options-chain.step.ts, steps/options-strategy.step.ts, steps/options-recommendation.step.ts. Create services/OptionsDataService.ts, services/OptionsStrategyService.ts, services/OptionsCalculatorService.ts. Follow existing patterns from FinanceDataService. Emit events: options.chain.retrieved, options.strategy.analyzed, options.trade.recommended. Integrate recommendations into response-coordinator.step.ts alongside stock data and AI analysis.

- Options data APIs and limitations. Primary source: Yahoo Finance (yahooFinance.options(symbol)). Returns: calls, puts arrays with contract details. Greeks may be missing for some contracts (handle gracefully). Alternative source: Alpha Vantage (no official options endpoint, limited). Rate limiting: Yahoo allows ~100 requests/hour. Cache options chain data: refresh every 15 minutes during market hours, hourly after market close. Store last_updated timestamp. Validate data: ensure bid < last_price < ask, open_interest ≥ 0, IV between 0 and 500%.

- Options mathematics and formulas. Breakeven for call: strike + premium_paid. Breakeven for put: strike - premium_paid. Max profit for covered call: (strike - stock_purchase_price) + premium_received. Max loss for covered call: stock_purchase_price - premium_received (stock can go to $0). Max profit for bull call spread: (higher_strike - lower_strike) - net_premium_paid. Probability ITM approximation: abs(delta) × 100. Greeks: delta (price sensitivity), gamma (delta change rate), theta (time decay per day), vega (IV sensitivity). Use Black-Scholes for theoretical pricing if needed.

- Strategy-specific logic and validation. Covered call: requires owning 100 shares per contract (validate capital_available). Protective put: requires owning shares. Spreads: must have same expiration, different strikes. Iron condor: 4 legs (short call spread + short put spread). Validate combinations: bull call spread needs long call strike < short call strike. Calculate net debit/credit: for credit spreads (iron condor, covered call), ensure premium_received > commission costs. Reject invalid strategies: "Cannot create bull call spread with inverted strikes."

- Real-world trading considerations. Include commission costs: assume $0.65 per contract (configurable). Calculate breakeven adjusted for commissions. Account for bid-ask spread: use mid-price = (bid + ask) / 2 for calculations, warn if spread > 10% of mid-price (illiquid option). Minimum liquidity filter: require open_interest > 50 and volume > 10 for recommendations. Assignment risk: warn if short option position ITM near expiration. Early exercise: note American options can be exercised anytime (affects protective puts, covered calls).

- Testing with comprehensive scenarios. Create mock options chains: generate calls and puts with realistic strikes (current_price ± 20%, increments of $5), expirations (weekly, monthly), prices (use Black-Scholes or simple intrinsic + time value), greeks (delta 0-1 for calls, -1-0 for puts), IV (20-60%). Test each strategy: verify P/L calculations match expected outcomes, test breakeven accuracy, validate max profit/loss. Test edge cases: very high IV (200%), deep ITM options (delta ~1.0), expiring today (theta impact). Create test/options-calculator.test.ts, test/options-strategy.test.ts.

- Performance and scalability. Options chains can be large: AAPL has 50+ expirations × 50+ strikes × 2 (calls/puts) = 5000+ contracts. Implement filtering: only fetch expirations within next 90 days unless user requests more. Only analyze strikes within ±20% of current price. Use streaming processing: process contracts as they arrive, don't wait for entire chain. Implement concurrent limits: process max 5 symbols simultaneously. Cache strategy calculations: if inputs unchanged, return cached recommendations. Monitor memory: limit stored options data to 100MB.

- User experience and insights. Provide clear explanations: "A covered call generates income by selling call options against owned stock. Best used when you're neutral to slightly bullish." Include risk warnings: "Max loss is unlimited if stock price falls to $0. Consider protective puts for downside protection." Visual indicators: 🟢 high probability, 🟡 moderate risk, 🔴 high risk. Compare strategies: show 3 strategies side-by-side with pros/cons. Learning mode: include "Why this strategy?" and "When to use?" sections. Confidence scores: based on IV levels, liquidity, technical setup.



Begin with a simple design. List all services, steps, and data structures (OptionsChain interface, Strategy interface, Recommendation interface). Describe the flow: options data fetch → chain parsing → strategy analysis → P/L calculation → recommendation generation → presentation. Explain each strategy (covered call, protective put, spreads, straddle) with formulas for P/L and breakeven. Explain how to source options data and handle API limitations. Explain integration with existing finance-agent components (use stock price from FinanceDataService, combine with sentiment data for recommendations). Do not output any code until I say "continue."
```

---

## Summary

These 5 prompts cover distinct features that extend the finance-agent capabilities:

1. **Portfolio Tracker & Rebalancing Advisor** - Helps users manage and rebalance investment portfolios
2. **Real-time Stock Alert System** - Monitors stocks with technical indicators and triggers alerts
3. **Sentiment Analysis Dashboard** - Analyzes news sentiment and tracks sentiment trends
4. **Financial Report Generator** - Creates professional reports in PDF, Excel, and other formats
5. **Options Chain Analyzer** - Analyzes options strategies with P/L calculations and recommendations

Each prompt follows the structure of the example:
- Clear role definition and context
- Important constraints (no interactive apps, no git commands, code only)
- Detailed background explaining the problem
- 5 numbered features with specific technical requirements
- "Points to remember" section with implementation details
- Request to design first before coding
