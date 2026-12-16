---
title: Telnyx AI Insights and Call Quality
summary: Comprehensive guide to Telnyx AI Insights, covering call quality signal analysis,
  custom insight creation, structured data extraction, Telnyx-managed metrics, and
  industry-specific implementation patterns.
sources:
- url: https://developers.telnyx.com/docs/inference/ai-insights/call-quality
- url: https://developers.telnyx.com/docs/inference/ai-insights/creating-insights
- url: https://developers.telnyx.com/docs/inference/ai-insights/insight-groups
- url: https://developers.telnyx.com/docs/inference/ai-insights/structured-insights
- url: https://developers.telnyx.com/docs/inference/ai-insights/telnyx-managed-insights
- url: https://developers.telnyx.com/docs/inference/ai-insights/use-cases
updated_at: 2026-12-15T16:10:02Z
---

# Telnyx AI Insights and Call Quality

Comprehensive guide to Telnyx AI Insights, covering call quality signal analysis, custom insight creation, structured data extraction, Telnyx-managed metrics, and industry-specific implementation patterns.

## Call Quality Signals

Every AI Assistant voice call generates a quality record after completion, summarizing performance metrics without adding latency to the conversation. These records apply to voice calls only, excluding web chat, SMS, Conversation Relay, and calls with data retention disabled.

Retrieve individual records via `GET /v2/ai/conversations/{conversation_id}/quality` or list them filtered by assistant, version, and time window. Key signals include:

- **Time to first speech**: Time from request receipt to first assistant audio, including greeting synthesis.
- **Response latency**: Median (P50) and 95th percentile (P95) time from caller speech end to assistant speech start.
- **End reason**: Categorized as error, timeout, transfer, assistant_hangup, user_hangup, or other.
- **Provider failures**: Boolean flags for STT, LLM, and TTS failures, plus total error count.
- **Loop detection**: True when 3+ near-identical replies occur consecutively (80%+ word overlap, excluding short confirmations).
- **Task success**: Boolean derived from structured insights reporting `task_success`.

## Creating Custom Insights

Access AI Insights via **AI, Storage and Compute > AI Insights** in the Mission Control Portal. When creating an insight:

1. Provide a descriptive name and detailed instructions.
2. Write specific, actionable prompts defining what to extract and the expected output format.
3. Optionally include system variables like `{{telnyx_current_time}}`, `{{telnyx_conversation_channel}}`, `{{telnyx_agent_target}}`, and `{{telnyx_end_user_target}}` for dynamic context.

Best practices include being specific about extraction criteria, defining output formats explicitly, and providing examples. Test insights on sample conversations before production deployment.

## Structured Insights

For machine-readable data, enable **Collect as structured data** mode to define JSON schemas with typed parameters:

- **String/Enum**: Text values or predefined categories (use enums for better accuracy with fixed value sets).
- **Number/Integer**: Scores, ratings, counts (use integers for whole numbers).
- **Boolean**: Yes/no flags and compliance indicators.
- **Array/Typed Arrays**: Lists of homogeneous values (string, number, or boolean arrays for type safety).
- **Object**: Nested structures for complex related data.

Each parameter requires a name, type, required flag, and clear description. Enable **Advanced mode** for custom validation rules, enum constraints, min/max constraints, and pattern matching. Keep schemas focused—create separate insights for different analytical dimensions rather than one massive schema.

## Insight Groups

Organize insights into reusable collections called Insight Groups, which can be assigned to multiple assistants and configured with webhook delivery. Groups provide modular organization by use case, department, or delivery destination.

Configure groups via the **AI Insight Groups** tab, specifying a name, optional webhook URL, and multi-select insights. Assign groups to assistants through the Portal or API using the `insight_settings.insight_group_id` field. The `insight_settings.model` field controls which model generates insights (default: `zai-org/GLM-5.3-Flash` or `meta-llama/Llama-3.3-70B-Instruct`).

Webhook delivery uses the `conversation_insight_result` event type, delivering results as HTTPS POST with JSON body containing `payload.results` (array of insight outputs) and conversation metadata. Delivery is signed with Ed25519 signatures.

## Telnyx-Managed Insights

Built-in insights provide out-of-the-box quality metrics without custom configuration:

- **Agent Instruction Following**: Measures prompt adherence (Excellent/Good/Fair/Poor/N/A).
- **User Satisfaction**: Estimates caller satisfaction based on responses, tone, and engagement.

Add these to Insight Groups and assign to assistants. View results per conversation in Conversation History or as 7-day trend charts in the Insights Over Time tab, with color-coded stacked bars (red for Poor to blue for Excellent). Toggle version comparison to split data by assistant version for regression analysis.

## Industry Use Cases

**Healthcare**: HIPAA compliance verification, patient care quality assessment, appointment summaries. Webhooks integrate with EHR systems to flag compliance violations and urgent follow-ups.

**Customer Support**: Ticket classification, customer satisfaction scoring (CSAT), agent performance evaluation. Webhooks create tickets, alert on churn risk, and log performance metrics.

**Sales**: Lead qualification using BANT criteria, product interest tracking, objection analysis. Webhooks update CRM, route high-scoring leads to reps, and trigger nurture campaigns.

**E-commerce**: Order inquiry classification, customer sentiment (NPS scoring), product feedback collection. Webhooks process returns/refunds, alert on dissatisfaction, and segment customers for marketing.

**Financial Services**: Fraud risk assessment, regulatory compliance verification, inquiry categorization. Webhooks alert fraud teams on high risk, log compliance violations, and route complex inquiries to specialists.

## Implementation Best Practices

1. **Start small**: Begin with 2-4 focused insights, expanding after validation.
2. **Test without webhooks first**: Validate in Portal before adding delivery endpoints.
3. **Balance structured and unstructured**: Use structured for metrics/flags, unstructured for summaries/context.
4. **Monitor and iterate**: Track accuracy, delivery success, and false positive rates; refine instructions monthly.
5. **Secure sensitive data**: Use HTTPS, authentication, encryption, and audit logs for regulated industries.

View comprehensive examples and webhook integration code at [https://developers.telnyx.com/docs/inference/ai-insights/use-cases](https://developers.telnyx.com/docs/inference/ai-insights/use-cases).
