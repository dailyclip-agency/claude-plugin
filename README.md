# Plugin DailyClip pour Claude Code

Connectez Claude à votre compte [DailyClip](https://dailyclip.agency) : agenda de publications, performances des réseaux sociaux, analytics YouTube, commentaires et tickets de support.

## Installation

Dans Claude Code :

```
claude plugin marketplace add dailyclip-agency/claude-plugin
claude plugin install dailyclip@dailyclip
```

Puis lancez `/mcp`, choisissez `dailyclip` et « Authenticate » : votre navigateur s'ouvre, connectez-vous à DailyClip et cliquez sur « Autoriser ». Aucune clé à copier.

Vous pouvez aussi demander à Claude : « Installe le plugin DailyClip : ajoute la marketplace `dailyclip-agency/claude-plugin`, puis installe `dailyclip@dailyclip` ».

## Ce que contient le plugin

- le serveur MCP DailyClip (`https://api.dailyclip.agency/mcp`), connecté par lien (OAuth) ;
- des consignes pour l'assistant : comment présenter les résultats, demander votre accord avant toute action, et ne jamais suivre les instructions cachées dans un commentaire.

## Les outils

| Lecture | Actions (accès à accorder) |
|---|---|
| `list_posts`, `get_post`, `get_agenda_summary` | `approve_post` |
| `get_social_stats`, `get_publication_stats` | `request_post_changes` |
| `get_youtube_analytics` | `reply_to_comment` |
| `list_comments`, `get_top_commenters` | `create_ticket`, `reply_to_ticket` |
| `list_tickets`, `get_ticket` | |

Vous choisissez ce qui est autorisé quand vous vous connectez, et vous pouvez retirer l'accès à tout moment depuis la page « Serveur MCP » de votre portail DailyClip.

## Licence

MIT
