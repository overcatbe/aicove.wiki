# From a terminal

The window does all of this; these are the same actions as commands.

| Command | Does |
|---|---|
| `aicove` | open the window |
| `aicove start NAME` | load a launcher's model, or a persona on its model |
| `aicove stop` | stop the model |
| `aicove stop all` | stop the model and the tools marked for it |
| `aicove status` | what is running |
| `aicove list` | launchers and personas |
| `aicove info` | this machine's launchers as JSON (what another machine asks for) |
| `aicove chat PERSONA` | that persona's chats |
| `aicove agent` | the agents and how they last ran |
| `aicove agent run ID` | run one now (`aicove agent help` for the rest) |
| `aicove chat PERSONA "message"` | a new chat (loads the persona's model when needed) |
| `aicove chat PERSONA last "message"` | go on with its latest chat (or give a chat's id) |
| `aicove tools` | the tools and whether they run |
| `aicove tools start NAME` / `stop NAME` | one tool |
| `aicove passwords` | names of the password entries (never the passwords) |
| `aicove passwords sync` | sync the password store |
| `aicove check` | the same as Check on the Settings tab |

---
*Made from the guide inside AIcove (`cove/data/guide.md`); it opens with the **?** button.*
