## Model Context Protocol (MCP)
Standardizes how large language models (LLMs) and AI applications or agents connect to external data sources. 

MCP servers offers  
    - Tools \
    - Resources \
    - Prompts to take actions and get updated data from the backend service. 

![MCP Server](image.png)
## BigQuery MCP Server    
BigQuery MCP Server gives your AI agents a direct, secure way to analyze data in BigQuery. This fully managed MCP server removes management overhead, enabling you to focus on developing intelligent agents.

For more info refer [Official Bigquery MCP Server](https://docs.cloud.google.com/bigquery/docs/use-bigquery-mcp)

### Local Run 

```
uv tool run --with "mcp==1.29.*" --from "google-adk[mcp]==2.4.*" adk web --allow_origins="*" --port 8080 ./src/bigquery_mcp_server
```

### Deploy to Cloud Run

```
uv tool run --from "google-adk[mcp]==2.4.0" --with "mcp==1.29.0" \                                                                
  adk deploy cloud_run \
      --with_ui \
      --project $GOOGLE_CLOUD_PROJECT \
      --region $GOOGLE_CLOUD_REGION \
      --service_name bq-data-agent \
      --app_name data_agent \
      src/bigquery_mcp_server \
      -- \
      --allow-unauthenticated \
      --max-instances 1 \
      --labels dev-tutorial=codelab-cloud-run-adk-gemini-bq-mcp \
      --set-env-vars GOOGLE_GENAI_USE_ENTERPRISE=True,GOOGLE_CLOUD_PROJECT=${GOOGLE_CLOUD_PROJECT},GOOGLE_CLOUD_LOCATION=${GOOGLE_CLOUD_LOCATION}
```

### Working App
![Working App](ss.png)