# @ssojet/skills

SSOJet skills for AI coding agents. Skills covering Authentication, Team Management, SCIM, and more.

## Usage

Currently, you can incorporate these skills into your AI agent's workflow by following these steps:

1.  **Clone this repository** or copy the `skills` directory.
2.  **Import the Skill**:
    *   For **local agents**: Copy the specific skill folder (e.g., `skills/authentication/oidc-hosted-page`) into your project's `.antigravity/skills/` or equivalent directory.
    *   For **context-aware agents**: Instruct the agent to "read the skill definition at [path/to/SKILL.md]" before starting a task.

## Skills

### Authentication

| Skill | Description |
| :--- | :--- |
| [`ssojet-auth-oidc`](./skills/authentication/oidc-hosted-page/SKILL.md) | Implement OIDC Authorization Code flow using the SSOJet Hosted Login Page |

### Management

| Skill | Description |
| :--- | :--- |
| [`ssojet-management-team`](./skills/management/team-management/SKILL.md) | Implement team creation, member management, and invitations via API |

### Provisioning

| Skill | Description |
| :--- | :--- |
| [`ssojet-provisioning-scim`](./skills/provisioning/scim/SKILL.md) | Set up and handle SCIM 2.0 provisioning and deprovisioning events |

## References

| Reference | Description |
| :--- | :--- |
| [`ssojet-docs`](./references/ssojet-docs/) | General SSOJet documentation and guides |
