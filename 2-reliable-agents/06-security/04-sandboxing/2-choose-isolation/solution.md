1. **Anthropic's code execution tool** is a good fit. The task is Python data analysis, the container comes with data libraries, has no internet access, and you don't operate it. Upload the CSV for the model to work on. Check that sending the export to the provider fits your data-handling rules ([Data leakage](info:data-leakage)).

2. **Stronger isolation.** Many unrelated tenants share machines, and any one of them could try to attack the platform or each other. A container's shared kernel is too thin a wall here. Use microVMs or gVisor, typically through a hosted sandbox service, with one sandbox per seller session and no network.

3. **A locked-down container** on your own servers is reasonable: the code is Node.js, the data stays in your infrastructure, the team knows Docker, and all scripts come from your own agent working on your own data. Use the settings from the article, mount the export read-only, and keep the network off.

In all three, the same rules hold: no secrets inside, no general network access, resource and time limits, and the output treated as untrusted.
