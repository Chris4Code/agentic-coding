# GitLab custom external agents: feature flag, self-hosted models, offline operation

Manual research note, 19 December 2026. Pages fetched on that date (all HTTP 200), read for one question: can an open-source harness such as OpenCode run air-gapped as a GitLab custom external agent? **Nothing was installed or tested.**

Pages read:

1. https://docs.gitlab.com/user/duo_agent_platform/agents/external/
2. https://docs.gitlab.com/administration/gitlab_duo_self_hosted/
3. https://docs.gitlab.com/administration/feature_flags/
4. https://docs.gitlab.com/user/duo_agent_platform/agents/external_examples/
5. https://docs.gitlab.com/administration/gitlab_duo_self_hosted/offline_deployment/

Not read: the feature flags API page, the Duo Agent Platform prerequisites, the add-on page for "GitLab Duo Agent Platform Self-Hosted", GitLab's offline cloud licensing FAQ.

## The feature flag `ai_catalog_create_third_party_flows` (page 1)

- It gates the creation of custom external agents: "if the `ai_catalog_create_third_party_flows` feature flag is enabled, you can create an external agent with the AI Catalog and configure it to run in your environment."
- The section "Create a custom external agent" is marked "Offering: GitLab Self-Managed". "On GitLab.com, you cannot create custom external agents." Dedicated is not listed for this section.
- History: `ai_catalog_third_party_flows` introduced in 18.6 (enabled on GitLab.com) and enabled on Self-Managed and Dedicated in 18.8. "Changed ... in GitLab 18.8 to require an additional flag named `ai_catalog_create_third_party_flows`. Disabled by default." No removal of the flag is recorded.
- Inconsistency: the page intro says "The availability of this feature is controlled by a feature flag. The flag is enabled by default." It does not name the flag, and it sits next to the statement that the create flag "must also be enabled".
- Status: no Experiment/Beta/GA label for the custom-agent section. Only "Add GitLab-managed agents to other instances" is "Status: Experiment" (18.8).
- Tier: "Premium, Ultimate". No add-on is named on this page.

## Enabling a feature flag on Self-Managed (page 3)

- Console: `sudo gitlab-rails console` (Linux package) or `sudo -u git -H bundle exec rails console -e production` (source install).
- `Feature.enable(:<flag>)`, `Feature.disable(...)`, `Feature.enabled?(...)`, `Feature.remove(...)`. It can be scoped, e.g. `Feature.enable(:<flag>, Project.find(<id>))`. `Feature.enable` always returns true, even if the application does not use the flag.
- Warnings, quoted:
  - "Before enabling a disabled feature flag in a production GitLab environment, it is crucial to understand the potential risks involved."
  - "Data corruption, stability degradation, performance degradation, and security issues may occur."
  - "problems caused by using features that are disabled by default aren't covered by GitLab Support."
  - "Features that are disabled by default may change or be removed without notice."

## The custom external agent definition (pages 1 and 4)

- YAML fields:
  - `image`, e.g. `node:22-slim`.
  - `commands`.
  - `variables`: CI/CD variable names; "A custom external agent requires the variables that its configuration declares."
  - `injectGatewayToken` (boolean; introduced 18.4): "When you use GitLab-managed credentials: Set `injectGatewayToken: true`". It injects `AI_FLOW_AI_GATEWAY_TOKEN` and `AI_FLOW_AI_GATEWAY_HEADERS`. Its default is not stated.
  - `id_tokens` (introduced 19.2; each entry needs an `aud` claim).
- "External agents use GitLab-managed credentials through an AI Gateway"; "GitLab-managed credentials are available for only Anthropic Claude and OpenAI Codex."
- The page says external agents "make network calls to third-party AI providers". It does **not** explicitly say whether a custom agent may call a self-hosted model endpoint.
- Every external agent receives `AI_FLOW_GITLAB_HOSTNAME` for API calls.
- Examples (page 4) cover only Claude Code and Codex. There is no OpenCode or other open-source example. Both examples point at GitLab's cloud proxy:
  - `ANTHROPIC_BASE_URL="https://cloud.gitlab.com/ai/v1/proxy/anthropic"`
  - `model_providers.gitlab.base_url="https://cloud.gitlab.com/ai/v1/proxy/openai/v1"`
  - Both also download glab from gitlab.com, plus npm/apt packages, at runtime.
- Agents run in CI/CD: "In the AI Catalog, you can enable external agents that run in CI/CD pipelines".

## "Not available on GitLab Duo with self-hosted models" (page 1)

- It appears under the page header as "Model information: Not available on GitLab Duo with self-hosted models", with no further explanation.
- The page covers both GitLab-managed and custom external agents. It does not say whether the restriction applies to custom agents. **Unresolved.**

## Offline operation (pages 2 and 5)

- To set up an offline environment, you must receive an opt-out exemption from cloud licensing before purchase. Prerequisite: "GitLab 18.9 or later with an offline cloud license." "With an offline cloud license, GitLab does not contact the Customers Portal to check Agent Platform usage quotas." Offline flow execution was introduced in 18.9.
- With an offline licence the instance does not connect to customers.gitlab.com:443, cloud.gitlab.com:443 (Cloud AI Gateway) or duo-workflow-svc.runway.gitlab.net:443.
- Images to transfer: the AI Gateway image, the Agent Platform flows executor image (its tag must match what the GitLab version requests), and the vLLM image with model weights. The flow's CI/CD job does not contact gitlab.com for `duo-cli` only with executor v0.0.11 and later. A setting covers runners without public internet access.
- Billing: "For customers with an offline license, billing uses an Enterprise License Agreement for GitLab Duo, and you must have the GitLab Duo Agent Platform Self-Hosted add-on" (since 18.8). Online licences are billed by usage (since 18.9).
- **No page states whether custom external agents work on an instance with an offline licence.**

## Inference (not documented)

An image with OpenCode preinstalled, `injectGatewayToken` not set, and variables pointing at a self-hosted model endpoint could plausibly run as a custom external agent on a runner without internet access. Two open questions decide whether that works: the self-hosted-models restriction and offline-licence support for custom agents. The fallback is OpenCode as an ordinary CI/CD job, which needs no Duo licence and no feature flag but loses the Duo integration.
