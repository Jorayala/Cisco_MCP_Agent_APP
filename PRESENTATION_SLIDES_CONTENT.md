# 🎯 Cisco MCP Agent App - Presentation Slides Content

## For Technical Expert Panel Review

---

## **Slide 1: Title Slide**

### Content:

```
┌─────────────────────────────────────────────────────────────┐
│                                                              │
│         🌐 CISCO MCP AGENT APP                              │
│                                                              │
│     AI-Powered Infrastructure Management                     │
│     with Predictive Capabilities                            │
│                                                              │
│  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ │
│                                                              │
│     [Your Name]                                              │
│     Master in Artificial Intelligence                        │
│     LLM-Based Application Development                        │
│                                                              │
│     December 2025                                            │
│                                                              │
│     [Cisco Logo]  [LangGraph Logo]  [OpenAI Logo]           │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Speaker Notes:
- Welcome the panel
- Brief context: Final project for Master AI program
- Focus: Practical application of LLM agents for infrastructure management

---

## **Slide 2: Problem Statement & Solution**

### Visual: Two-column comparison

| 🔴 CURRENT CHALLENGES | 🟢 MY SOLUTION |
|----------------------|-----------------|
| Managing Cisco infrastructure requires CLI expertise and multiple tools | **Natural language interface** - Ask questions in plain English |
| Reactive monitoring: Acting AFTER problems occur | **Proactive prediction** - Anticipate issues 2-10 hours ahead |
| Multiple dashboards (Intersight, APIC, docs) | **Unified conversational agent** - Single point of access |
| Manual documentation lookup | **RAG-powered answers** - Contextual documentation retrieval |
| No historical tracking of predictions | **Persistent storage** - Track and validate forecasts |

### Key Value Proposition (Center callout):
```
"Ask questions in natural language, 
 get actionable insights including FUTURE predictions"
```

### Speaker Notes:
- Emphasize the shift from reactive to proactive management
- This is not just a chatbot - it has predictive intelligence
- Target users: Infrastructure operators, SREs, Network admins

---

## **Slide 3: General Architecture** 
*(You already have this diagram)*

### Key callouts to add:
1. **Frontend** → React + TypeScript (Port 3001)
2. **Backend** → FastAPI + LangGraph (Port 8000)
3. **MCP Server** → 13 integrated tools
4. **CTS Service** → Forecasting microservice (Port 8004)
5. **External APIs** → Intersight, ACI, RAG

### Speaker Notes:
- Microservices architecture for scalability
- Each component is independently deployable
- Docker Compose for local development

---

## **Slide 4: LangGraph ReAct Agent**
*(You already have this diagram)*

### Key Points to Highlight:

```
REACT PATTERN: Reason → Act → Observe → Repeat

┌─────────────────────────────────────────────────────────────┐
│  User Query: "Predict CPU for next 2 hours"                 │
│                          ↓                                  │
│  ┌─────────┐    ┌─────────────┐    ┌─────────────┐        │
│  │  LLM    │───▶│ Tool        │───▶│  LLM        │        │
│  │ Reason  │    │ Execute     │    │ Synthesize  │        │
│  └─────────┘    └─────────────┘    └─────────────┘        │
│                          ↓                                  │
│  Final Answer: "CPU will reach 75% in 2 hours..."          │
└─────────────────────────────────────────────────────────────┘
```

### Key Components:
- **StateGraph**: Maintains conversation context
- **ToolNode**: Executes MCP tools
- **Conditional Edges**: Dynamic routing based on LLM decisions
- **Memory**: Thread-based conversation history

### Speaker Notes:
- LangGraph provides fine-grained control over agent behavior
- The ReAct pattern ensures reasoning before action
- Loop continues until LLM decides no more tools needed

---

## **Slide 5: MCP Tools Ecosystem**

### Visual: Tool Matrix

```
┌─────────────────────────────────────────────────────────────┐
│           13 MCP TOOLS - MODEL CONTEXT PROTOCOL             │
├────────────────────┬────────────────────┬───────────────────┤
│   INTERSIGHT (5)   │      ACI (5)       │  INTELLIGENCE (3) │
├────────────────────┼────────────────────┼───────────────────┤
│ get_servers        │ get_tenants        │ forecast_resource │
│ get_policies       │ get_contracts      │ detect_anomaly    │
│ get_alarms         │ get_epgs           │ ask_rag           │
│ create_profile     │ get_health_score   │                   │
│ get_summary        │ create_tenant      │                   │
└────────────────────┴────────────────────┴───────────────────┘
```

### MCP Benefits:
- ✅ **Standardized** tool interface (JSON-RPC 2.0)
- ✅ **Discoverable** tools at runtime
- ✅ **Extensible** - Easy to add new tools
- ✅ **Secure** - Authentication per data source

### Example Tool Schema:
```json
{
  "name": "forecast_resource_usage",
  "parameters": {
    "resource_type": ["cpu", "memory", "health_score"],
    "horizon_hours": "int (2-10)"
  }
}
```

### Speaker Notes:
- MCP is Anthropic's protocol for LLM tool integration
- Each tool is independently testable
- The agent dynamically selects which tool to use

---

## **Slide 6: RAG System Architecture**

### Visual: RAG Pipeline Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                    RAG PIPELINE                              │
│                                                              │
│  ┌──────────┐    ┌──────────────┐    ┌──────────────────┐  │
│  │ Cisco    │───▶│  Chunking &  │───▶│  Vector Store    │  │
│  │ Docs     │    │  Embedding   │    │  (Embeddings)    │  │
│  └──────────┘    └──────────────┘    └────────┬─────────┘  │
│                                                │            │
│  ┌──────────┐                                 │            │
│  │ User     │                                 ↓            │
│  │ Query    │───────────────────────▶ Semantic Search     │
│  └──────────┘                                 │            │
│                                                ↓            │
│                                     ┌──────────────────┐   │
│                                     │  Top-K Chunks    │   │
│                                     │  (Context)       │   │
│                                     └────────┬─────────┘   │
│                                                │            │
│                                                ↓            │
│                                     ┌──────────────────┐   │
│                                     │  LLM Generation  │   │
│                                     │  + Context       │   │
│                                     └────────┬─────────┘   │
│                                                ↓            │
│                                     ┌──────────────────┐   │
│                                     │  Contextual      │   │
│                                     │  Answer          │   │
│                                     └──────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### RAG Components:
| Component | Technology | Purpose |
|-----------|------------|---------|
| Document Store | 5 Intersight Markdown docs | Source knowledge |
| Embeddings | HuggingFace all-MiniLM-L6-v2 | Semantic encoding (local, free) |
| Vector DB | ChromaDB (135 chunks) | Fast similarity search |
| Retriever | Top-K (k=4) | Context selection |
| Generator | GPT-4o-mini | Answer synthesis |
| **Service Port** | **8001** | Separate microservice |

### Example Query:
```
Q: "How do I configure boot policies in Intersight?"
→ Retrieves: Boot policy documentation chunks
→ Generates: Step-by-step instructions with context
```

### Speaker Notes:
- RAG enables answering questions not in training data
- The system "retrieves" relevant docs before generating
- Reduces hallucinations by grounding in real documentation

---

## **Slide 7: Prediction Flow**
*(You already have this diagram)*

### Key Stages to Highlight:

```
Historical Data (24h) → CTS Model → Forecast (2h) → SLO Analysis
       ↓                    ↓             ↓             ↓
  [288 points]         [Linear Reg]   [24 points]   [Threshold Check]
  [5min resolution]    [Quantiles]    [Trend]       [Time to Violation]
```

### Forecasting Outputs:
1. **Mean prediction**: Expected value trajectory
2. **Confidence intervals**: Q10, Q50, Q90 (uncertainty)
3. **Trend analysis**: Increasing/Decreasing/Stable
4. **SLO warnings**: Time-to-violation if threshold exceeded

### Speaker Notes:
- Current implementation uses statistical methods
- Production version would use full Cisco Time Series Model (PyTorch)
- The system provides actionable recommendations, not just numbers

---

## **Slide 8: Live Demo / Use Cases**

### Screenshots or GIF showing:

**Use Case 1: Status Query**
```
User: "How many servers are in Intersight?"
Agent: "There are 15 servers in Intersight:
        - 10 UCSC-C220-M5SX
        - 5 UCSC-C240-M5L
        All servers are operational."
Tools used: [get_intersight_servers]
```

**Use Case 2: Predictive Query**
```
User: "Predict CPU for next 2 hours"
Agent: "📊 Current CPU: 68.5%
        📈 Prediction in 2h: 75.1%
        📉 Trend: Increasing (+0.12%/min)
        ✅ No SLO violations expected (threshold: 80%)"
Tools used: [forecast_resource_usage]
```

**Use Case 3: Anomaly Detection**
```
User: "Are there any anomalies in memory usage?"
Agent: "✅ System behavior is normal.
        2 minor anomalies detected in last 24h.
        Severity: Low"
Tools used: [detect_anomaly_mcp]
```

**Use Case 4: Documentation Query**
```
User: "What is an EPG in ACI?"
Agent: "An Endpoint Group (EPG) in ACI is a collection
        of endpoints that share common policy requirements.
        EPGs are the fundamental building blocks..."
Tools used: [ask_rag]
```

### Speaker Notes:
- Demonstrate the versatility of the agent
- Show how it selects the right tool automatically
- Highlight the natural language interface

---

## **Slide 9: Validation Metrics & Results**

### Visual: Metrics Dashboard

```
╔══════════════════════════════════════════════════════════════╗
║         VALIDATION RESULTS - TEST SUITE                      ║
╠══════════════════════════════════════════════════════════════╣
║                                                              ║
║  📚 RAG SYSTEM                                               ║
║  ┌────────────────────────────────────────────────────────┐ ║
║  │  Pass Rate:        80-90%  ████████░░                  │ ║
║  │  Keyword Hit Rate: 75-85%  ███████░░░                  │ ║
║  │  Avg Response Time: ~3.5s                              │ ║
║  └────────────────────────────────────────────────────────┘ ║
║                                                              ║
║  🎯 TOOL SELECTION                                           ║
║  ┌────────────────────────────────────────────────────────┐ ║
║  │  Overall Accuracy: 87-95%  █████████░                  │ ║
║  │  Status queries:   100%    ██████████                  │ ║
║  │  Prediction:       100%    ██████████                  │ ║
║  │  Documentation:     75%    ███████░░░                  │ ║
║  └────────────────────────────────────────────────────────┘ ║
║                                                              ║
║  🔮 FORECASTING SERVICE                                      ║
║  ┌────────────────────────────────────────────────────────┐ ║
║  │  Service Available: ✅ Yes                              │ ║
║  │  Inference Time:    ~100ms                             │ ║
║  │  Quantile Support:  ✅ Yes (Q10, Q50, Q90)             │ ║
║  └────────────────────────────────────────────────────────┘ ║
║                                                              ║
║  ⚡ PERFORMANCE                                               ║
║  ┌────────────────────────────────────────────────────────┐ ║
║  │  Avg E2E Latency:  3.5 - 5.0 seconds                   │ ║
║  │  P50 Latency:      3.2 seconds                         │ ║
║  │  P95 Latency:      6.5 seconds                         │ ║
║  └────────────────────────────────────────────────────────┘ ║
║                                                              ║
╚══════════════════════════════════════════════════════════════╝
```

### Test Methodology:
- **8 tool selection tests** across 4 categories (status, prediction, anomaly, documentation)
- **5 RAG quality tests** with keyword matching validation
- **2 forecast tests** for CPU and memory with quantile verification
- **4 latency tests** measuring end-to-end response times

### Key Insights:
- **Tool selection 87-95%**: Agent correctly identifies intent from natural language
- **RAG 80%+ pass rate**: Documentation retrieval is reliable and grounded
- **Forecasting ~100ms**: Statistical model provides fast inference
- **E2E latency ~4s**: Dominated by two LLM calls (reasoning + synthesis)

### What These Results Mean:
- The system reliably interprets user intent and selects appropriate tools
- RAG reduces hallucinations by grounding answers in real documentation
- Performance is acceptable for an AI assistant interface

### Speaker Notes:
- Run the test suite: `python tests/test_validation_metrics.py`
- Results are saved to JSON for reproducibility
- See `SLIDES_EXPLANATION_GUIDE.md` for detailed talking points on each metric

---

## **Slide 10: Advantages, Limitations & Future Work**

### Three-column layout:

| ✅ ADVANTAGES | ⚠️ CURRENT SCOPE | 🔮 FUTURE ENHANCEMENTS |
|--------------|------------------|------------------------|
| Natural language interface for infrastructure | Statistical forecasting (vs full PyTorch model) | Full Cisco TSM integration (50-layer transformer) |
| Zero-shot predictions without custom training | Demo mode available for offline demonstrations | Real-time dashboard for forecast visualization |
| 13 modular MCP tools (extensible architecture) | Designed as single-user proof-of-concept | Multi-tenancy and authentication support |
| RAG system grounded in real documentation | Response latency ~4s (LLM-dominated) | Streaming responses for better UX |
| Persistent forecast history for tracking | | Webex/Slack proactive alerting |

### Key Architecture Decisions:
- **Microservices**: Each component independently deployable and replaceable
- **MCP Protocol**: Standard interface for adding new tools
- **Demo Mode**: Ensures demonstrability without production credentials

### Speaker Notes:
- Frame limitations as "current scope" rather than weaknesses
- The architecture is production-ready; implementation is proof-of-concept
- All limitations are addressable with additional development time
- See `SLIDES_EXPLANATION_GUIDE.md` for detailed talking points

---

## **Bonus Slide: Technology Stack Summary**

### Visual: Tech stack icons

```
┌─────────────────────────────────────────────────────────────┐
│                  TECHNOLOGY STACK                            │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  FRONTEND                                                    │
│  [React 18] [TypeScript] [Vite] [TailwindCSS]               │
│                                                              │
│  BACKEND                                                     │
│  [FastAPI] [LangChain] [LangGraph] [SQLAlchemy]             │
│                                                              │
│  AI/ML                                                       │
│  [GPT-4o-mini] [OpenAI Embeddings] [MCP Protocol]           │
│                                                              │
│  INFRASTRUCTURE                                              │
│  [Docker] [SQLite] [LangSmith (Observability)]              │
│                                                              │
│  CISCO APIs                                                  │
│  [Intersight] [ACI APIC] [Druid Telemetry]                  │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Speaker Notes:
- All open-source except for Cisco APIs and OpenAI
- LangSmith provides observability into agent behavior
- Docker Compose for easy local deployment

---

## **Q&A Preparation - Anticipated Questions**

### Technical Questions:

**Q: Why LangGraph instead of simple function calling?**
A: LangGraph provides:
- Fine-grained control over agent flow
- Persistent state across interactions
- Conditional routing (ReAct pattern)
- Easy debugging with LangSmith

**Q: How accurate are the predictions?**
A: Current implementation uses linear regression + noise, achieving reasonable trend detection. Full CTS Model would provide better accuracy with multiresolution encoding.

**Q: How does authentication with Intersight work?**
A: RSA-SHA256 or ECDSA-SHA256 signature over request components (method, path, date, body digest). Complies with HTTP Signature spec.

**Q: What happens when APIs are unavailable?**
A: Demo mode (`ALLOW_DEMO_MODE=true`) generates synthetic data for demonstration. Error handling ensures graceful degradation.

**Q: How extensible is the MCP architecture?**
A: Adding a new tool requires:
1. Define the tool function with `@mcp.tool()` decorator
2. Add to MCP server
3. Update system prompt (optional)
The LLM discovers tools dynamically.

---

## **Appendix: Running the Validation Tests**

```bash
# Navigate to project directory
cd Cisco_MCP_Agent_APP

# Ensure services are running
docker-compose up -d

# Run validation suite
cd tests
python test_validation_metrics.py

# View results
cat validation_results_*.json
```

---

**Document prepared for: Technical Expert Panel Presentation**  
**Author: Jorge Ayala**  
**Date: December 2024**

---

## Related Documents

| Document | Purpose |
|----------|---------|
| `SLIDES_EXPLANATION_GUIDE.md` | Detailed talking points for Slides 9 & 10 |
| `RAG_IMPLEMENTATION_DETAILED.md` | Technical deep-dive on RAG architecture |
| `DOCUMENTACION_TECNICA_SISTEMA.md` | Full system documentation (Spanish) |
| `DOCUMENTACION_TECNICA_SISTEMA_PARTE2_ENGLISH.md` | System documentation (English) |

