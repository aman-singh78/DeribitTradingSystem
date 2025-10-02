
Deribit Trading System - Comprehensive Documentation
System Overview
The Deribit Trading System is a high-performance application designed for trading and market analysis on the Deribit Cryptocurrency Exchange's TESTNET. Built using C++, the system integrates with the Deribit TEST API to provide real-time market data, order management, and portfolio tracking in a modular and extensible framework.

Key Architectural Goals
Performance: Low-latency execution of trades and market data updates.
Reliability: Stable WebSocket connections with robust error recovery.
Modularity: Independent components for maintainability.
Testability: Easy testing in a controlled environment.
Extensibility: Simple integration of new features and tools.
Core Components
1. WebSocket Layer
Library: Utilizes WebSocket++ for RFC6455-compliant communication.
Features:
Secure WSS protocol.
Asynchronous I/O operations.
Connection lifecycle management.
2. API Interface Layer
Functions:
Processes and formats JSON-based API requests and responses.
Manages rate-limiting and request queuing.
3. Authentication Module
Security Features:
API key-based authentication.
Secure token management.
Session handling with timeouts.
4. Order Management System
Capabilities:
Market and limit order processing.
Bulk cancellation and order modification.
Real-time tracking of order and position statuses.
5. Performance Monitoring
Analytics:
Latency and throughput tracking.
Stress testing for WebSocket connections.
Performance report generation.
6. User Interface Layer
Modes:
Basic menu-driven interface for beginners.
Advanced CLI for full system control.
Technical Stack
Core Language: C++
Build System: CMake
Libraries:
WebSocket++: WebSocket communication.
OpenSSL: Encryption and security.
JSON: Parsing and formatting.
Boost: Utility functions.
Readline: Command-line interface handling.
Operational Details
Connection Flow
Initialize core components at application startup.
Establish a WebSocket connection to wss://test.deribit.com/ws/api/v2.
Authenticate using API credentials.
Manage sessions and handle reconnections automatically.
Data Flow
Incoming Messages:
JSON parsing and validation.
Message routing to appropriate handlers.
Outgoing Commands:
Request formatting and queuing.
Rate limiting and response tracking.
Error Handling
Automated reconnections.
Timeout and invalid data management.
Session expiry recovery.
Installation
Prerequisites
C++ Compiler (e.g., g++)
CMake
Boost Libraries
OpenSSL




Usage Instructions
Starting the Application
Run the executable: ./deribit_trader
Type "Start" to initialize.
Follow on-screen prompts for interaction.
Basic Commands
help/man: Display available commands.
quit/exit: Terminate the application.
Deribit connect: Connect to Testnet.
Deribit <id> authorize: Authenticate session.
show <id>: Display connection details.
latency_report: Generate performance metrics.
Trading Commands
Deribit <id> buy: Place a buy order.
Deribit <id> sell: Place a sell order.
Deribit <id> modify: Modify an order.
Deribit <id> cancel_all: Cancel all orders.
Deribit <id> positions: Display current positions.
Symbol Subscription Commands
Deribit <id> subscribe [symbol]: Subscribes to a symbol for continuous order book updates.
Deribit <id> unsubscribe [symbol]: Unsubscribes from a symbol's real-time data stream.
Deribit <id> unsubscribe_all: Unsubscribes from all subscribed symbols.
Performance Optimization
Techniques
Connection Management:
Persistent WebSocket connections.
Heartbeat monitoring.
Data Processing:
Asynchronous operations.
Batch processing for efficiency.
Monitoring Tools:
Real-time latency tracking.
Resource usage monitoring.
Security Implementation
Connection Security:
SSL/TLS encryption.
Certificate validation.
Authentication Security:
Encrypted API key storage.
Token expiration handling.
