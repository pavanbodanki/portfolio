**Topics:** MCP

**Evidence type:** Community implementation release; not a revision of the MCP standard

**Source date:** November 29, 2026

## The development

Unity-MCP 1.17.0 changes how the integration enters a built application: runtime inclusion is disabled unless the developer explicitly enables the relevant build setting. The tools remain available in the Unity Editor. The release also includes Unity 7 compatibility work and build checks with and without the integration.

This is a concrete change to a community-maintained implementation. It does not mean every Unity MCP integration has adopted the same defaults, and it does not establish a general security guarantee for a running editor or published application. The useful distinction is between capabilities needed during development and capabilities deliberately included in the distributed product.

## Why it matters

An MCP connection exposes operations to an external client. Whether those operations exist only in an authoring environment or also in a shipped application is an architectural decision. A safe default can reduce accidental exposure, while deliberate runtime use still needs a clear purpose and access boundary.

## A practical example

**Hypothetical illustration, not a reported experiment.** Imagine a game-development team using an assistant to organize objects in an editor scene. That capability may be useful during authoring without belonging in the game delivered to players. I would inspect the actual build output and verify that enabling a development tool has not silently expanded the published application’s interfaces.

## My view

I like defaults that make consequential deployment choices visible. I would not want a prototype’s convenience connection to enter production simply because it was installed during development. At the same time, I would examine editor access separately; excluding a tool from the player build does not limit what an authorized editor client can do. The review should follow the actual deployment boundary.

## Questions I would discuss

### Does disabled runtime inclusion remove every risk?

No. I would still assess the editor connection, the clients allowed to reach it, and the operations it exposes. The release narrows one deployment path; it does not establish that all remaining execution environments have the same safeguards.

### Why does this belong in an MCP tracker?

It shows how a standard interface becomes a concrete software capability with lifecycle and packaging decisions. I would track implementation defaults alongside protocol changes because users experience the behavior of the deployed server, not only the abstract specification.

### What would I verify before shipping?

I would inspect the configured build and check the distributed artifact under the intended deployment conditions. If runtime tools are intentionally present, I would document their purpose, access model, and expected effects, rather than rely solely on a development setting’s label.

## Original sources

- [Release 1.17.0 · IvanMurzak/Unity-MCP · GitHub](https://github.com/IvanMurzak/Unity-MCP/releases/tag/1.17.0)

## Related image

![Unity-MCP makes runtime exposure an explicit build choice — related original-source image.](../images/2026-11-29_unity_mcp.svg)

Project illustration from the Unity-MCP 1.17.0 source tree; contextual artwork rather than a performance result.

**Credit:** Ivan Murzak and Unity-MCP contributors.

**Image source:** [https://github.com/IvanMurzak/Unity-MCP/tree/1.17.0](https://github.com/IvanMurzak/Unity-MCP/tree/1.17.0)

**Reuse status:** Repository declares Apache-2.0; retain the included license and notices. Third-party marks remain subject to their owners’ rights. Asset-specific terms were not separately verified.

**Changes:** Original downloaded SVG; no changes.
