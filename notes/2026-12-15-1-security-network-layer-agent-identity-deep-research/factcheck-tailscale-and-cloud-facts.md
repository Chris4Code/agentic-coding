# Fact-check addendum (2026-12-15)

Re-read of primary pages before drafting `src/security.md` § Network-layer agent identity and
`src/special-use-cases/agent-identity-with-tailscale.md`. Supplements the raw files of
2026-12-14 (Tailscale) and 2026-12-15 (network layer); where they differ, this file is newer.

## Tailscale

* [Pricing](https://tailscale.com/pricing): Personal "$0 Free forever", up to 6 users; Standard $8, Premium $18 per user and month. "50 tagged resources included; add more for $1/month each." Ephemeral minutes per month: Personal 1,000, Standard 1,000, Premium 10,000. An ephemeral device present for more than four hours counts as a standard tagged resource. FAQ: "we are currently not enforcing the hard limits or overages of ACL groups, multiple tailnets, tagged resources, and ephemeral resources." Aperture and PAM are "platform extensions" without a listed price. Tailnet Lock is not mentioned on the page.
* [Tailnet Lock](https://tailscale.com/kb/1226/tailnet-lock) (last validated 2 Dec 2025): "available for the Personal and Enterprise plans"; mutually exclusive with device approval; auth keys must be signed with `tailscale lock sign` on a trusted node; OAuth clients and workload identity federation are not mentioned.
* [Workload identity federation](https://tailscale.com/docs/features/workload-identity-federation) (last validated 7 Dec 2026): command is `tailscale up --client-id=${CLIENT_ID} --id-token=${IDENTITY_TOKEN} --advertise-tags=tag:ci` (v1.90.1 or later). **Correction:** the 2026-12-14 raw file omits `--client-id`. `ephemeral` defaults to true, `preauthorized` to false; both are set as URL parameters on the client ID. The issuer must be publicly accessible. Scope needed: `auth_keys`.
* [GitHub Action](https://tailscale.com/kb/1276/tailscale-github-action): inputs `oauth-client-id`, `audience`, `tags`; permission `id-token: write`; the node is ephemeral and pre-approved.

## Others

* [VPC Service Controls release notes](https://docs.cloud.google.com/vpc-service-controls/docs/release-notes): agent identities in ingress and egress rules are GA since 29 June 2026. **Correction:** the preview entry is dated 16 March 2026, not 6 June 2026.
* [Agent Gateway](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/agent-gateway-overview): no status label for the product as a whole; GKE is Preview, Cloud Run outbound and cross-cloud are Limited Preview. "By default, all connections are blocked unless an explicit IAM policy grants access."
* [Cloudflare Mesh](https://blog.cloudflare.com/mesh/) (14 April 2026): quotes confirmed. Identity-aware routing for nodes and agents is described as a goal, without a date.
* [Red Hat](https://next.redhat.com/2026/06/10/wiring-zero-trust-identity-for-ai-agents-spiffe-token-exchange-and-kagenti/): quote confirmed verbatim.
* [NetBird Agent Network](https://docs.netbird.io/agent-network): "currently in Beta", open source, self-hostable, provider key held server-side.
* [AWS IAM agent identity (preview)](https://aws.amazon.com/blogs/security/aws-iam-now-gives-each-ai-agent-and-workload-its-own-identity-preview/): article body could **not** be re-read; only the title was confirmed. Details rest on the first research pass.
