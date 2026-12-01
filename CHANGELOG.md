# **DESIGN STUDIO - Changelog**

### **Authors**: 
*Gabriele Panico* <br>
*Dario De Pascalis* <br>
*Giovanni Troisi* <br>
### **Copyrigth**: 
*Tiledesk SRL*

# features-2612/data-table-ft 01/12/2026
- **added** (features-2612/data-table-ft): **Data Table** action is shown only when the feature token has `DTB` (`DTB:T`); with `DTB:F` or no `DTB` it is hidden from the actions menu. Flows that already contain it are not affected

# 1.42.0-rc3
- **fixed** (feature/barge-in): the barge-in timing fields use the same text and placeholder colors and font as the selects of Voice settings

# 1.42.0-rc2
- **fixed** (feature/barge-in): the barge-in timing fields of Voice settings have the same layout as the other voice settings: one per row, label above, a box as wide and bordered as the selects, grey hint below

# 1.42.0-rc1
- **added** (feature/barge-in): under the **Barge-in** switch of Voice settings, five optional fields: **Bot volume while the user talks (%)**, **Restore volume after (ms)**, **Max lowered time (ms)**, **Guard time (ms)** and **Minimum words to interrupt**. They are saved as the `BARGE_IN_DUCK_VOLUME`, `BARGE_IN_DUCK_RELEASE_MS`, `BARGE_IN_DUCK_MAX_MS`, `BARGE_IN_GUARD_MS` and `BARGE_IN_MIN_WORDS` globals; empty means the default, out-of-range values are not saved. Same fields as design-studio-v3 3.4.0-rc2

# 1.41.3-rc1
- **added** (features-2611/conditions-when): reply filters offer all 38 comparisons of the Condition, as in the Design Studio V3: besides the 16 they had, *exists*, *does not exist*, *is not empty*, *does not contain*, *does not end with*, *does not match regex*, *is true*, *is false*, the 6 date comparisons and the 8 list comparisons (contains, does not contain, length). They are read by the engine from the `when` formula, so they need tiledesk-chatbot 3.1.3-rc1 or later (stage) and, in production, the release of features-2611/reply-filters-when
- **added** (features-2611/conditions-when): **Ignore uppercase and lowercase**, a checkbox under the value of text comparisons (is equal to, contains, starts with, ends with and their negations), in the Condition and in reply filters. Off by default. It gives back the case-insensitive filters that new reply filters lost in July (*starts with ignore case*, *contains ignore case*), and makes *ends with* case-insensitive again for whoever needs it
- **changed** (features-2611/conditions-when): *exists* is written `exists(x)` and *does not exist* `!exists(x)`: a variable set to null does not exist. Conditions saved as `!isUndefined(x)` keep their meaning until they are saved again; reopened, *does not exist* is no longer shown as *is undefined*
- **fixed** (features-2611/conditions-when): a text comparison with a number, `x == "1"`, reopened and saved again lost its quotes and became a comparison of numbers
- **fixed** (features-2611/conditions-when): the panel of the old Condition no longer breaks on an operator it does not know
- **changed** (features-2611/conditions-when): operator labels as in the V3 ("is equal to (number)" instead of "equal As Numbers"); the `when` grammar (`json-condition-when-grammar.md`) updated
- **added** (features-2611/conditions-when): `npm run test:condition`, the specs of conditions and filters (`utils-condition.spec.ts`)

# 1.41.2
- **changed**: remoteConfig: true

# 1.41.2-rc4
- **changed**: AI models aligned to the Design Studio V3 (list of 12/11/2026, the same as the dashboard): new Claude 5.5 and Fable, GPT-6 and GPT-6.1, Gemini 4 and 3.8 Flash, Command A Translate, gpt-oss, MiniMax M2.7 and Muse Spark Open; Gemini image models and duplicates removed. New ids `claude-opus-4-5-20251101`, `deepseek-flash`, `gemini-omni-1.1-flash`: their multipliers in `AI_MODELS` must use them. Actions on a model no longer listed are unchanged
- **changed**: new AI actions, also those added by the AI chat, start with gpt-5.4-mini instead of gpt-4o; the temperature is fixed at 1 for gpt-6.x too, as for gpt-5.x
- **added**: an agent of another Design Studio version (`ds_version` `v3`, `v4`..., or the older `attributes.dsVersion`) is not opened here: a dialog, then it reloads in its console (`cds-v3`, `cds-vN`) on the same agent and route, also when switching flow; locally the dialog sends to the dashboard. Agents without a label open as before. Brings back the block removed in 1.40.16-rc33
- **added**: specs in `npm run test:models` and `npm run test:version`

# 1.41.2-rc3
- **added**: **Set rating** has a new choice, **Save to**: **Conversation rating** (the default, as before) or **AI evaluation**, which saves the value and the message in the conversation attributes `ai_rating` and `ai_sentiment`. The webhook called when a conversation is closed runs before the user rates in the chat: with AI evaluation the user rating and the AI evaluation never overwrite each other. **Get rating** has the matching choice, **Read from**. The block preview shows it when AI evaluation is chosen. The engine runs them as `saveTo` and `readFrom` (`rating` or `attributes`); actions without them keep working as before
- **changed**: **Force update** of **Set rating** is hidden in the panel and in the block preview, not removed: it is not needed while the close webhook runs before the user rates. A value already saved on an action still works

# 1.41.2-rc2
- **added**: **Set rating** and **Get rating** have a new optional field, **Request ID**, the conversation to rate or read. It takes a variable `{}`; empty means the current conversation. A webhook flow has no conversation of its own, so there it must be set: for a webhook called when a conversation is closed, use `payload.payload.request_id` (not `request_id`, which in a webhook is the id of the run). It is shown in the block preview when set. The engine runs it as `requestId`


# 1.41.2-rc1
- **changed**: the **Vibe Coder** (the AI agent chat) is hidden in this Design Studio, for every chatbot type and even when `agentChatUrl` is configured: no left rail tab, no chat panel, no Vibe Coder tab in the settings, and no flow built from a prompt. It is switched off in code by `AGENT_CHAT_SWITCH` in `agent-chat.config.ts`
- **changed**: merged `master-pre`. **Set rating** now uses the connector catalog of this line (`TRUE_FALSE` exits, like Web request) in place of its own connector handling. The action works as before: **Success** and **else** exits, **Assign error to**
- **added**: new action **Set rating** (category Special), for chatbots, voice, webhook and copilot agents. It sets the rating of the conversation, from 1 to 5: the value is a text field that also takes a variable `{}`, with the values 1-5 to pick below it. An optional **Rating message** (text with `{}`) is saved as the comment of the rating. **Force update**, unchecked by default: when unchecked the rating is set only if the conversation has none yet; when checked it is always overwritten. Like Web request it has two exits: **Success** (rating saved, or kept because already given) and **else** (invalid value or request failed), with **Assign error to** (`rating_error` by default) holding the reason. The engine runs it as `set_rating` (`rating`, `ratingMessage`, `forceUpdate`, `assignErrorTo`, `trueIntent`, `falseIntent`). Design Studio v3 has the action without message, exits and error variable for now
- **added**: new action **Get rating** (category Special), for chatbots, voice, webhook and copilot agents. It reads the rating of the conversation and its comment and saves them in two variables, `rating_value` and `rating_message` by default, both renamable. The engine runs it as `get_rating` (`assignRatingTo`, `assignRatingMessageTo`). Same action as Design Studio v3

# 1.41.1
- **changed**: remoteConfig: false

# 1.41.0
- **added**: voice_mode system-defined flow variable

# 1.40.17
- **changed**: the "Return to agent" action is offered in every chatbot and voice agent, no longer only inside a sub agent, as in the Design Studio V3; existing flows are unchanged

# 1.40.16-rc33
- **changed** (master-pre): every agent opens in this console again, those of the new Design Studio (V3) included: the alert "Agent managed by the new Design Studio" and the block on opening are gone, also when switching flow. Connections edited here on a V3 agent are saved the legacy way and do not update its connectors list

# 1.40.16-rc32
- **changed** (master-pre): an agent of the new Design Studio is recognised by the `ds_version` field of the bot, where the server keeps the label since 2.30.0, and still by the label or the connectors list inside its attributes for the agents saved before; the field wins when the two disagree. Such an agent is not opened here and is sent to the new Design Studio, as before

# 1.40.16-rc31
- **added** (master-pre): an agent managed by the new Design Studio (`dsVersion: v3`, or a connectors list in its attributes) is not opened here: an alert offers to open it in cds-v3 (`cdsV3BaseUrl` / `CDS_V3_URL`, same route) or to go back to the dashboard. Checked before the blocks load, also when switching agent from the header or the AI chat
- **removed** (master-pre): the connectors refactor (lists in the agent attributes) leaves this line: it lives in the V3 Design Studio only. master-pre is back to 1.40.16-rc28

# 1.40.16-rc28
- **fixed** (master-pre): in the start box detail panel the title no longer overlaps its icon, and the icon always takes the title colour
- **changed** (V3/design-vibe-coder): V3 start boxes (web, webhook, empty default fallback) share one fixed-size two-row card: blue header with icon, readable title and the out connector; white body with a one-line description (webhook: `POST` + path)
- **changed** (V3/design-vibe-coder): the block detail panel header has a fixed height and a `--blu` title
- **fixed** (V3/design-vibe-coder): the drag image of an action is white with rounded corners, without the hover background
- **changed** (V3/design-vibe-coder-STAGE): the Scheduled start uses the same card, with its schedule summary and status badge
- **changed** (V3/design-vibe-coder-STAGE): the white drag image also covers the shared action list and the events list
- **fixed** (master-pre): in the start box detail panel the title is `--blu` and centred, every icon is `--blu` and the buttons are compact

# 1.40.16-rc27
- **added** (start-boxes-manager): the AI chat manages the flow's start boxes with the new `start_point` tool: adds, configures and removes the Webhook and Scheduled boxes, and can disable the Web start. Removing a box asks the user to confirm; the answer of `get_project_capabilities` lists each start box with its status and settings
- **changed** (start-boxes-manager): AI chat edits that touch start boxes are guarded (no duplicate box, no edits to a box being changed, read-only flows refused) and placed by the layout next to the other start boxes

# 1.40.16-rc26
- **added** (V3/vibe-coder-ocr-guards): the AI chat knows the project's integrations (name and whether a key is set, never the value) and the agent's Global names, so it picks the service for an action by itself, e.g. OpenRouter to read an attachment, and knows whether the Global holding the key still has to be created
- **added** (V3/vibe-coder-ocr-guards): after each AI chat edit, a web request that authenticates through a Global the agent does not have gets a warning telling the chat to have the user create it before testing the flow. A warning, not a refusal; all agents
- **changed** (V3/vibe-coder-ocr-guards): the AI chat also receives the agent's language, so the texts the flow shows can be written in it

# 1.40.16-rc25
- **changed** (V3/vibe-coder-ocr-guards): the AI chat can no longer write a plain-text API key into a web request (headers, url or body); it is told to use an agent Global instead, e.g. `Bearer {{openrouter_api_key}}`. All agents, chat edits only
- **changed** (V3/vibe-coder-ocr-guards): keys already in a web request reach the AI chat masked, and sending the mask back is refused

# 1.40.16-rc24
- **added** (master-pre): the Vibe Coder model setting is a searchable picker grouped into Curated and All OpenRouter models, each with its price and context size; a saved model that is no longer available is shown and must be replaced before saving

# 1.40.16-rc23
- **changed** (V3/design-vibe-coder): V3 start and fallback icons share one colour on the flow and in the blocks panel: web start green, webhook start violet, scheduled start orange, empty default fallback light blue
- **changed** (V3/design-vibe-coder): V3 empty default fallback is dark like the start block, with a white title
- **changed** (V3/design-vibe-coder): the labels of the three start boxes are white

# 1.40.16-rc22
- **changed** (V3/design-vibe-coder): the AI chat opens from its own tab, on top of the left rail, with a new icon; the header button is gone
- **changed** (V3/design-vibe-coder): V3 connectors all centred on the block edge
- **changed** (V3/design-vibe-coder): the block stays highlighted while its action's detail panel is open
- **changed** (V3/new-blocks-actions-design): V3 empty default fallback: grey, white title and icon, grey ring when selected

# 1.40.16-rc21
- **fixed** (V3/vc-new-agent): AI chat links saved without `#` no longer stop the flow; broken ones are repaired on load

# 1.40.16-rc20
- **fixed** (master-pre): V3 block exit dot sits on the block's edge again, aligned with the last action

# 1.40.16-rc19
- **changed** (V3/vc-new-agent): V3 empty default fallback styled like the start block
- **fixed** (V3/vc-new-agent): V3 iteration block shows again its "list done" exit, which the AI chat can connect
- **changed** (V3/vc-new-agent): in V3 the AI chat makes the default fallback answer every message, with a warning when it is not wired

# 1.40.16-rc18
- **fixed** (master-pre): an agent created from a prompt does its job on every message, not only on the first one. The AI chat was told to connect the fallback to a block with a fixed message, and did: after the first answer every new message got only that sentence. It is now told to follow the default fallback pattern, which puts the job that repeats in the fallback's branch
- **fixed** (V3/new-blocks-actions-design): a block moves by grabbing it anywhere -- the body of its actions included -- and it is selected wherever you press it, fields and buttons included. Both used to need the exact spot to say so, which every redesign of the block left a little smaller
- **changed** (V3/new-blocks-actions-design): selecting an action no longer unselects its block: the highlight is one, the block's, and clicking an action opens its detail panel as before -- but only on a click, not at the end of a drag
- **changed** (V3/new-blocks-actions-design): the block list shows an icon for the start boxes too -- the webhook's own yellow, and the clock of the scheduled one -- so the places a conversation can begin are told apart at a glance, as they already are on the flow

# 1.40.16-rc17
- **added** (V3/new-blocks-actions-design): a block takes the colour of the family of the action it holds -- most used green, AI blue, flow orange, integrations purple, special red, start points green -- and the connectors leaving it follow. However the block was created, and a colour picked by hand still wins
- **changed** (V3/new-box-left): the AI chat and one of the other three panels -- subagents, blocks, actions -- are open side by side instead of one at a time, and those three are narrower to leave the flow more room. The chat has left the tab strip: it closes from its own header and reopens from the button in the header, which is there only while it is closed
- **changed** (V3/new-box-left): opening an agent brings the three panels back as they were left on it, while the AI chat always opens whatever was saved
- **added** (V3/new-blocks-actions-design): hovering an action whose name does not fit shows it in full -- but not while on the *i* -- and its icon lights up as in the block list, except where the plan does not include it. Each category dot carries its family's colour
- **fixed** (V3/new-box-left): closing a panel from the arrow in its header is remembered, and so is the actions tab; the arrow itself is visible again, and the three panels slide open and closed

# 1.40.16-rc16
- **fixed** (master-pre): in an agent started by a webhook or a schedule, the AI chat can end a path by closing the conversation. The V3 rule against close blocks used to refuse it, so a periodic check that found nothing wrong left its conversation open

# 1.40.16-rc15
- **fixed** (V3/new-box-left): dragging an item onto the flow no longer leaves a gap in the palette: the row stays where it is for the whole gesture
- **changed** (V3/new-box-left): the palette no longer reorders itself while you drag, and what follows the pointer is the row as the browser draws it

# 1.40.16-rc14
- **added** (feature/scheduled-start-point): a flow can start on a schedule: drag *Scheduled* from *Start points*, choose when it repeats (every N minutes or hours, daily, weekly, monthly) and in which timezone, and the data each run receives. The schedule goes live when the agent is published, and the box shows whether what you see is live

# 1.40.16-rc13
- **changed** (V3/new-box-left): the left side opens one tab at a time -- AI chat, subagents, blocks, actions -- from vertical tabs on the flow's edge, which stay visible while the panel is closed and are how it reopens. Pressing the open tab closes it and gives the canvas the full width. The AI chat button has left the header: the chat opens from its own tab
- **changed** (V3/new-box-left): opening an agent always starts on the AI chat. Moving between an agent and its subagents keeps the tab you are working in, and creating a subagent comes back to the subagents list
- **changed** (V3/new-box-left): actions are a panel with a search box and categories that expand inside it, instead of a drawer that appeared on mouse-over at the canvas edge. Dragging onto the flow works as before
- **added** (V3/new-box-left): every action carries an *i* that shows its description after a moment, and the box stays open long enough to reach it and follow the link inside
- **changed** (V3/new-box-left): blocks, actions and subagents share one look -- rows, icons, colours, spacing and animations decided in one place instead of three -- and the left panel is as wide as the AI chat
- **added** (V3/new-box-left): blocks that were never renamed are listed again, in a section of their own
- **fixed** (V3/new-box-left): the stage no longer comes back with every tab closed, and opening or closing the AI chat no longer stutters on a full conversation

# 1.40.16-rc12
- **changed** (feature/webhook-chatbot-hitl): the requester name of conversations started by a webhook defaults to the chatbot name: a new Webhook start box saves it as source name, and an empty source name shows it and uses it

# 1.40.16-rc11
- **changed** (features/voiceStreaming_attribute): system variable `voiceStreaming` renamed to `voice_mode` (chatbot and voice agents)

# 1.40.16-rc10
- **fixed** (feature/webhook-chatbot-hitl): the Webhook start box shows only the button that opens its panel, like the Web start box: it can no longer be deleted, duplicated, recoloured or tested from the block toolbar, so its start point stays in step with the flow. It is deleted from its panel

# 1.40.16-rc9
- **added** (feature/webhook-chatbot-hitl): a flow can be started by a webhook: drag *Webhook* from the new *Start points* section of the palette, connect the box to the flow, and copy its production or development URL. The box panel sets the name the conversations show as requester, turns the start point on and off, and runs *Test webhook start*
- **added** (feature/webhook-chatbot-hitl): *Invite human*, *Remove human* and *Remove current bot* actions, so a flow started by a webhook can bring operators in, let them go when it no longer needs them, or hand the conversation over to them completely
- **changed** (feature/webhook-chatbot-hitl): the start block is shown as *Web start*; a flow keeps working as before when it is started from the widget

# 1.40.16-rc8
- **added** (V3/vc-new-agent): while the described agent is being built the canvas says so and asks you to wait, and the message goes when the chat is done. It does not appear for edits asked in the chat, where the work is already visible

# 1.40.16-rc7
- **fixed** (V3/reply-filter-operators): *exists* and *does not exist* tell the truth about a variable set to null, and stay the same operator when the condition is reopened — *does not exist* used to read back as *is not defined*. A filter saved in the previous form is rewritten on the next save

# 1.40.16-rc6
- **changed** (V3/reply-filter-operators): the comparisons added in 1.40.16-rc5 stay in the reply filters only. The editor of filters saved earlier and the previous condition go back to the options they had, being evaluated another way

# 1.40.16-rc5
- **added** (V3/vc-new-agent): an agent created from the dashboard with a description of what it should do opens with the AI chat already building its flow, block by block
- **changed** (V3/vc-new-agent): when the AI chat cannot be reached the description is handed back instead of lost, and it is used once only: reloading the page does not start a second build
- **added** (V3/reply-filter-operators): reply filters and conditions offer every comparison again — exists, does not contain, true/false, before and after a date, list contents and length — after 1.40.16-rc2 cut the picker down to 16

# 1.40.16-rc4
- **added** (features/voiceStreaming_attribute): system variable `voiceStreaming` (chatbot and voice agents) — true while voice is streaming, false otherwise
- **changed** (features/voiceStreaming_attribute): ElevenLabs STT models — `scribe_v2`, `scribe_v2_realtime` and `scribe_v2_medical` are active; legacy `scribe_v1` / `scribe_v1_experimental` are inactive
- **changed** (features/voiceStreaming_attribute): ElevenLabs TTS model list only includes models with `can_do_text_to_speech: true`

# 1.40.16-rc3
- **fixed** (V3/vibe-coder-multi-conditions): the canvas no longer stays on the loading screen when the agent holds a condition with several cases. It waits for every connection it expects, and the exits of the cases and of the *else* were not among the ones it knew how to recognise
- **changed** (V3/vibe-coder-multi-conditions): the AI chat knows the multi-case condition and uses it when there are more than two ways out, instead of chaining one condition per branch. It is also told what goes wrong: the order decides, and an empty case or an early negative test leaves everything below it unreachable
- **changed** (V3/vibe-coder-multi-conditions): the AI chat can no longer put an action that exists only in the V3 editor into an older agent; the request is refused with the reason. Editing one already on the agent stays possible
- **fixed** (V3/vibe-coder-multi-conditions): a case written by the chat gets the identity its connector hangs off, and a destination that does not exist on the canvas is refused instead of being saved and silently cleared later

# 1.40.16-rc2
- **fixed** (features-2026/ds-JSONCondition-V1-V2): the reply filter picker offers again only the 16 operators the server evaluates. It had regressed to all 38, and a filter using one of the others was never evaluated: the message it guarded vanished with nothing said
- **fixed** (features-2026/ds-generic-bug-fix-41): *contains ignore case* and *starts with ignore case* are selectable again in the legacy filter and condition, after being dropped although the server evaluates them

# 1.40.16-rc1
- **changed** (V3/master-V3-multi-conditions): on V3 agents the block holding a condition with several cases no longer shows its own outgoing point. The action's exits are its cases and the *else*, so a connector started from the block would never be travelled at runtime — the same behaviour the other conditions already have
- **added** (V3/multi-conditions): a condition can hold several cases instead of a single test with two exits. They are evaluated in order, the first one that matches sends the conversation to its own block, and when none matches the flow takes the *else* branch. Cases are numbered and can be reordered, because the order decides what below them stays reachable; one left without a condition never fires and says so. It replaces the chain of one-condition blocks, one per branch
- **added** (V3/multi-conditions): a text comparison can ignore uppercase and lowercase — a checkbox on text operators only, off by default, so every condition already saved keeps comparing exactly as it did
- **changed** (V3/multi-conditions): **ends with** now compares case exactly, like *starts with* and *contains* beside it. On its own it used to ignore case, so a flow could take a branch nobody intended and nothing on the screen said why
- **fixed** (V3/multi-conditions): comparing text against a value written only in digits, such as *is equal to 1*, turned into a comparison between numbers when the condition was reopened and lost its quotes at the next save, quietly changing what it tested. It affects the condition already in use, not only the new one
- **fixed** (V3/reply-filter-operators): *esiste* e *non esiste* dicono il vero su una variabile messa a null, e restano lo stesso operatore quando la condizione si riapre: *non esiste* si rileggeva come *non e' definita*. Un filtro salvato con la forma precedente viene riscritto al primo salvataggio

# 1.40.15
- **added**: Adds OpenRouter to the AI action model picker

# 1.40.15-rc14
- **changed**: the AI actions the AI chat builds (AI Prompt, AI Condition, Ask knowledge base) get a model the project really has — chosen by the chat for the task, and checked by the studio — instead of always falling back to GPT-4o
- **fixed**: a Tiledesk native MCP server the AI chat attaches to an AI Prompt is also added to the project's MCP servers, as picking it from Native Tools would, so both MCP dialogs show and manage it
- **changed**: the flow the AI chat reads no longer carries the address or the headers of the project's own MCP servers, so their credentials never reach the chat or its model
- **added**: the AI chat that builds agents asks the studio what the project can use before it builds: the actions of the element panel for this agent (the ones a plan does not unlock are reported as such) and the MCP servers an AI Prompt can call, native and the project's own, with their tools
- **changed**: the AI chat can no longer add an action the project does not have, or attach an MCP server or tool the project does not have: the change is refused with the reason, and nothing is applied. What is stored for an attached server is built by the studio, never taken from the chat
- **changed**: the element panel and the AI chat read the list of available actions from one place, so they cannot disagree

# 1.40.15-rc13
- **changed**: the left panels come back the way you left them on that agent — the AI chat and the blocks list, remembered per agent. With no earlier choice the chat is open and the blocks list closed. The chat did not merely start open before: it reopened on every flow switch, so closing it and stepping into a subagent brought it back
- **fixed**: a connector is no longer lost when the block at its far end is drawn late. Drawing one needs both blocks on screen, and after a large AI chat edit the second could still be missing: that connector disappeared until the page was reloaded. The canvas now checks and completes what is missing
- **changed**: on V3 agents each row of the blocks list carries its own action's icon instead of one icon for all, and drops the action counter, which on those agents is always one
- **changed**: in the reply action there is more room below the settings

# 1.40.15-rc12
- **added**: three actions on every release in the history. **View** shows that version full screen, read-only, without leaving the Design Studio. **Republish** puts it back online and leaves the flow you are editing alone: it is the button formerly called *Restore*. **Restore** does the opposite, cannot be undone, and says what will be lost before you confirm
- **changed**: publishing an agent now covers its subagents. The panel lists the agent and every subagent, ticks the ones with changes waiting, and publishes them in one go; if some go through and others fail it says which is which, and trying again only retries what failed. An agent without subagents sees the panel exactly as before
- **fixed**: the dot marking unpublished changes goes out when the flow has really been published, and only for the flows that were — not merely because the publish panel was opened
- **fixed**: **centre the flow** fits it into the part of the stage you can actually see, instead of the whole area, which includes what the blocks panel covers and what runs past the window. The flow used to land off to one side, and part of a wide flow stayed out of view
- **fixed**: deleting a subagent that another agent still uses now says why it cannot be deleted, instead of leaving the attempt without any visible outcome

# 1.40.15-rc11
- **fixed**: blocks and connectors are completed as soon as the AI chat stops working, including when the work fails or is cancelled. The check used to run on a timer and missed anything longer, leaving connectors that appeared only after a page reload

# 1.40.15-rc10
- **fixed**: on V3 agents, a long AI chat conversation no longer drifts back to the rules of the older agents: the agent's version now travels with every answer the Design Studio gives the chat, instead of being sent once at the start

# 1.40.15-rc9
- **added**: in the chatbot's Voice settings, a "Barge-in" switch lets users interrupt the bot while it is speaking in a web-widget voice conversation. Off by default; it is saved with the other voice settings and needs the speech proxy with barge-in support. Shown for web-widget chatbots only

# 1.40.15-rc8
- **changed**: the editor version that subagents of V3 agents are born with, whether created from the panel or by the AI chat, is set per deploy through the CHATBOT_VERSION variable, with no rebuild. When the deploy does not set it, the usual value applies
- **changed**: the close button in the AI chat header is easy to see: it used to be very light grey on white, now it takes the title's blue and is a little larger
- **fixed**: with the AI chat open, the log panel no longer runs under the widget preview: its width follows the space that is left, also when the chat is opened, closed or resized
- **changed**: when a new block appears on the stage (created by hand, pasted, dragged out of a connector or added by the AI chat) the view stays where you left it: the block no longer pulses and the stage no longer moves to centre on it. Its connectors are still drawn straight away

# 1.40.15-rc7
- **changed**: dropdowns close by themselves as soon as the page or a panel is scrolled: before they stayed open, detached from the field they belong to. Scrolling inside the options list keeps the dropdown open
- **changed**: in the AI settings header the preview is always shown in full, open or closed, and the system context sits on the last line, on a single line ending with an ellipsis and with no label in front. The title is no longer pushed out of view when there are many options
- **changed**: on V3 agents the empty fallback block is narrower and its title is centred in the pill, and the start block's icon is white with a green outline
- **changed**: on V3 agents a block's outgoing point takes the look of a condition's "true" branch: a large green dot, both when it is free and when it is connected, instead of the small white one
- **changed**: on V3 agents the fallback block, as long as it stays empty as it is created, looks like the start block: a pill instead of the card the other blocks have, and its outgoing point stays grey, inside the block on the right-hand side. If an action is added to the fallback it goes back to being a block like the others, green outgoing point included
- **changed**: on V3 agents the start block is more compact: below the title there is no longer the gap that on the other blocks separates the title from the action


# 1.40.15-rc6
- **Change**: AI actions on Gemini Agent Platform models now transmit the server to the backend using the new field name instead of `agentPlatformServer`; agents saved prior to the change continue to function and realign upon the first model modification.

# 1.40.15-rc5
- **changed**: when the AI chat finishes working, the flow is laid out again left to right, one step per column and branches stacked without overlaps, and the view fits the whole flow. Connectors follow the blocks, including the ones the chat moved itself. One undo step reverts the layout together with the chat's last change; text-only edits move nothing
- **added**: while the AI chat is working it says so: a progress bar under its header, the "Working" state lit, and a line at the foot of the conversation naming what it is doing and for how long. All of it goes quiet as soon as the chat is done

# 1.40.15-rc4
- **fixed**: when the AI chat moves blocks on the canvas, the connectors follow them straight away; before, they only settled after a page reload
- **changed**: the AI chat no longer lays the flow out when it finishes: blocks stay where they were created or dragged by hand, and the view does not move. The only automatic placement left is the branches of a newly forked block, stacked in a column

# 1.40.15-rc3
- **fixed**: the AI chat, now open by default, stayed blank when an agent was opened
- **changed**: the AI chat opens by default when an agent is opened (V3 and legacy). The header button is shown only while the chat is closed, with a new icon and a "Show chat" tooltip; the chat closes from its own top bar. On V3 agents the blocks/sub agents side panel starts closed
- **changed**: when the AI chat finishes adding, deleting or reconnecting blocks, the whole flow is laid out again left to right, without overlaps, and the view fits the flow. One undo step reverts it, together with the chat's last change; text-only edits move nothing
- **fixed**: when the AI chat finishes editing, missing connectors are drawn instead of appearing only after a page reload
- **changed**: on V3 agents the AI chat follows the V3 editor rules (one action per block, question and answer in separate blocks, empty fallback, protected start and fallback, conversation closed only from a button); a change breaking a rule is rejected with the rule name. Legacy agents are unchanged
- **changed**: sub agents created from a V3 agent are V3
- **changed**: every new block on the stage is highlighted and centred, as in the widget simulation
- **fixed**: all incoming and outgoing connectors of a new block are drawn; connectors to blocks created after a deletion were being cleared
- **changed**: switching or deleting an agent or sub agent no longer reloads the page: the canvas refreshes in place and the AI chat stays open
- **removed**: the old AI agent generator (create from prompt, AI edit panel, version history), already disabled. Existing agents still open with the V3 editor; the integrated AI chat (Flow Builder), publishing and agent selector are unaffected

# 1.40.15-rc2
- **changed**: in agents created with AI the conversation is never closed by the flow itself. A close is there only when the user asks for it by pressing a button ("nothing else, close the chat"), and nothing follows that choice. This replaces the earlier rule, which also allowed a close after a long activity that was finished
- **changed**: in V3 agents the block that asks the user for a reply uses the same outgoing point as every other block, the one on the bottom-right edge, instead of a second dot hanging beside the action: it is connected like any other block and its destination is chosen from the block's panel. Agents created with the previous editor are untouched

# 1.40.15-rc1
- **changed**: which Design Studio opens on an agent is decided **only** by the version the agent carries, declared by whoever creates it: the creation date is no longer taken into account. Agents without it, which is every agent created so far, open in the previous editor. The declared version is set per environment, separately from the product version
- **changed**: agents created and edited with AI come out more compact and lean on the AI blocks: one knowledge base search instead of a block per question, one AI routing instead of a tree of conditions, an open question instead of a deep menu
- **changed**: messages in agents created with AI use the simple reply instead of the advanced one, questions and button menus included; and the conversation is no longer closed at the end of a path, so the last message stays readable. The chat is closed only after a long activity that is finished, or when the user chooses to close it
- **changed**: in V3 agents the blocks that end the conversation no longer show the block's outgoing dot: close, handoff to an operator, back to the queue, hand over to another agent, and change department when it starts the department's bot. Existing agents and connections already made are untouched
- **fixed**: in V3 agents a block that asks the user for a reply had no outgoing point at all and could not be connected to anything. The outgoing point is now always there, and its destination can also be chosen from the detail panel
- **changed**: on the agent chat branch the V3 AI authoring stays inactive behind a single switch, off by default: nothing is removed, and one environment can turn it on from the remote config. The agent chat stays active as before

# 1.40.14-V3
- **added**: **Design Studio V3** — agents created from 07/09/2026 open in a simplified editor: one action per block, no action dragging and no inline controls, "Add action" only where it belongs, and the block is moved by grabbing the action's header. The block's outgoing dot is shown only where it really is the block's only way out. Agents created earlier are left exactly as they were
- **added**: the editor version is **declared by the agent itself** when it is created and read back when it is opened, so an agent built with V3 stays on V3 even if the cutoff date is moved. Agents that carry no version, which is every agent created so far, are still decided by their creation date
- **added**: **create an agent with AI** — a dialog where the agent is described, with a gallery of examples, a choice of model among those available, and an interview that fills in the request one question at a time. It ends with an editable final prompt and a preview of the flow; the agent it produces is always a new one and never touches the open agent. The interview survives in the browser tab until the agent is created
- **added**: **the agent's AI panel** — inside every V3 agent a right-hand panel shows the agent's history and takes a change request in plain language, previews it and applies it only on confirmation. It lists versions and releases, with manual save, restore, copy, and reuse of the prompt in the generator
- **added**: every restore is preceded by an automatic save, so it can be undone, and before confirming it warns when that version uses departments, knowledge bases, tables or agents the project no longer has. What is online does not change until it is published again
- **changed**: an agent created with AI no longer carries the generation data in its own attributes: prompt, interview and generated flow live in the agent's history on the server, off the message path
- **added**: an **agent selector in the header** to move between agents without leaving the editor, and **delete agent** with an explicit confirmation. On V3 agents only
- **changed**: an **empty defaultFallback block** no longer accepts actions, by any route: nothing can be dropped into it, and neither the "Add action" button nor the placeholder are shown. Agents that still hold a reply inside it stay editable
- **changed**: on this branch the **V3 AI authoring**, meaning the create dialog and the AI panel, is **off** behind a single switch: nothing is removed and one environment can turn it back on from the remote config. The agent chat stays active
- **fixed**: after an agent is created with AI the Design Studio re-reads the blocks several times before reporting connections it could not keep, so large agents no longer show a false error

# 1.40.14-rc13
- **fixed**: an agent imported from an older version with a "JSON Condition" block whose operator is no longer among the known ones broke the canvas on every redraw ("Cannot read properties of undefined (reading 'name')"). The block now shows the saved operator as it is, so it can be corrected by hand, and conditions without a second operand no longer break the rendering

# 1.40.14-rc12
- **added**: in the Native Tools dialog every Tiledesk server now shows its active tools, and the dialog has a "Close" button in the footer like the MCP servers one
- **added**: the tool selection modal has a "Close" button in its footer too

# 1.40.14-rc11
- **changed**: the default fallback block no longer accepts actions when it is empty — nothing can be dropped into it, and both the "Add action" button and the empty-block message are hidden. Chatbots that still keep a reply inside the default fallback are untouched and remain fully editable
- **changed**: in the release history, the "Restore" button is now "Re-publish" and carries a tooltip explaining that it puts that version back online without changing the chatbot you are currently editing

# 1.40.14-rc10
- **changed**: new look for the MCP servers dialog — header aligned to the left, search field with the magnifier inside it, the "New MCP server" and "Native tools" buttons right under the search bar, and a "Close" button in the footer
- **changed**: a server is added to the prompt with an explicit button instead of by clicking its card; once added the button becomes "Detach tools" and the server is marked as added
- **changed**: the edit icon is shown only on the servers already added to the prompt
- **changed**: native servers are marked with an outlined shield and show their description instead of the URL
- **added**: in the action, when no MCP tool is attached yet the section shows a dashed "Select MCP tools" call to action, which turns into "Manage MCP tools" as soon as a server is attached
- **added**: tooltips on every button of the MCP interface, both in the action and in the dialogs
- **changed**: smaller and lighter "Use tools to complete the operation" label
- **bug fix**: the "Manage MCP tools" button ignored its own size and was rendered bigger than intended
- **bug fix**: missing italian translations in the MCP interface

# 1.40.14-rc9
- **fixed**: when attempting to delete a subagent that is still in use by another agent, the error message returned by the service is now displayed, instead of the operation appearing to have no visible outcome.

# 1.40.14-rc8
- **added**: new **Gemini Agent Platform** provider in the AI model selector of the Ask KB, AI Prompt and AI Condition actions. Its models are read from the provider configured in the project integrations and are listed per server, so the action always runs on the server the model was chosen from
- **bug fix**: when the same model was offered by more than one provider or server (for example Gemini 2.5 Flash, available both from Google and from Agent Platform), the selector showed the wrong entry
- **changed**: opening an AI action is faster — the model list is now loaded in one go for every provider instead of one provider at a time
- **changed**: in the model selector the providers are grouped under their full name (OpenAI, Anthropic, Gemini Agent Platform, …) instead of their lowercase internal name

# 1.40.14-rc7
- **changed**: The left panel tabs return to **both with icon + label** and take up **half the width** — replacing the square button with just the magnifying glass introduced just below. The 12px font and padding have been reduced so that "Subagents" can be read in full in the remaining ~103px per tab; Tab icons from 16 to 18px
- **changed**: The **New subagent** button moves to the bottom of the list, immediately below the last subagent, and scrolls with it — it replaces the anchored footer introduced just below.
- **changed**: In the Subagents panel, the **search box** "Search a subagent" and the **parent` badge** are hidden: the markup has been removed, while the styles and filter logic (`onSearch`/`applyFilter`) have been preserved, so restoring them is a matter of a few lines.
- **changed**: The **parent` now uses the group icon, and each **subagent** uses a **little blue half-length person`. — A new `person` icon registered in `IconService`, derived from the paths already present in `actions/online_agents.svg` (head and shoulders, without the signal waves) and re-centered with a `translate` to avoid altering the original numbers.
- **changed**: icons panel rows from 18 to 20px and darker gray (`#5a6672`): the group icon is crowded and was difficult to read at the previous size. The **subagent** icon is drawn smaller (12x12 svg), but its box remains 20px, so the names remain aligned between the parent row and the subagent rows.
- **fixed**: In the Subagents panel, the icon size was applied only to the **active** row, so all the others rendered at the default `mat-icon` size (24px) instead of the expected one.
- **fixed**: the **Blocks** tab icon is no longer white — `search.svg` brings `fill="#FFFFFF"` into the asset, and the on-element attribute overrides the inherited color; The icon now follows the tab's color (gray, blue when active) like all the others.
- **changed**: The **New subagent** button is also visible **within a subagent**. The new agent is created under the **family parent**, not under the open subagent: it creates a sibling, not a nested subagent. The parent's ID is determined by the panel and stored in the modal's `data`, which previously derived it automatically with `id_faq_kb`; the button doesn't appear if that ID isn't resolvable.
- **changed**: The **Blocks** tab is now a square button with only the **magnifying glass** icon, which indicates at a glance that a block is being searched for from there. The label has moved to the tooltip, and the **Subagents** tab now occupies the entire remaining width.
- **changed**: Renamed three actions — **Invoke agent** -> *Move to another AI Agent*, **Invoke subagent** -> *Invoke Sub Agent*, **Transfer to a human** -> *Transfer to Human*. The new name is aligned everywhere it appears: in the action menu, the block label in the canvas, and the title in the panel documentation.
- **changed**: **Subagents** panel — the tab moves to first place (Blocks second) and is the default open tab **when the agent doesn't yet have a saved preference**: if the user chooses one, their preference wins (`getActiveLeftPanel` now distinguishes "no preference" from "Blocks," previously they were the same value). Both tabs have an icon; the tab resolution has moved to `ngOnInit`, so the Blocks panel is no longer mounted and immediately destroyed every time it's opened. The **New subagent** button is now a footer anchored to the bottom of the panel instead of above the list, so it remains accessible even when the list is long. Subagent icons have been replaced with SVGs registered in `IconService`, in line with the other DS icons. The subagent list is sorted **alphabetically** (cases and accents are ignored, numbers are compared as numbers: "Agent 2" before "Agent 10"); the parent always comes first.
- **added**: First unit tests on the Subagents panel — alphabetical sorting (extracted in `sortSubagentsByName`, pure function: uppercase, accents, numbers, empty list) and `getActiveLeftPanel` (preference absent, saved, separate families). ⚠️ **Not executable**: The repo's Karma harness doesn't run any tests (`Executed 0 of 0`, `404 /_karma_webpack_/main.js`) — pre-existing break, independent of these changes

# 1.40.14-rc4
- **changed**: `_tdActionType` of **Invoke subagent** is now `callsubagent` (was `replacebotv4`)
- **changed**: **Return to parent agent** is renamed "Return to agent", uses the **Return** action icon, and is again hidden outside a subagent
- **changed**: the **Return** action is available again in the menu, with its original name "Return"
- **added**: **Invoke Agent** preselects the start block when an agent is selected and clears the block when the agent is cleared, like **Invoke subagent**
- **bug fix**: Release History threw on releases without `publishedBy` and rendered nothing; the avatar is now hidden and the author left blank
- **changed**: the "Delete subagent" modal follows the standard DS modal style, on its own panel class so the shared `custom-dialog-container` is left untouched


# 1.40.14-rc3 
- **changed**: the "Replace AI Agent" action is renamed "Invoke Agent"
- **changed**: the "Invoke subagent" action (`replacebotv4`) now lists only the sibling subagents, excluding the current one, instead of every chatbot in the project
- **added**: NEW badge on the Invoke Agent and Invoke Subagent actions
- **changed**: the Sub Agent action is hidden from the Special actions
- **changed**: the subagent actions are available inside a subagent too (a subagent can invoke another subagent), superseding the `subagent_visibility: never` rule on **Invoke subagent**
- **bug fix**: inside a subagent the invocable agents are now the siblings (parent's subagents), excluding itself, instead of an empty list
- **added**: selecting a subagent preselects its start block
- **bug fix**: clearing the selected subagent left the previously selected block
- **changed**: the "Return" action is renamed "Return to agent"
- **added**: the Blocks/Subagents tab is kept across reloads and parent/subagent navigation
- **added**: delete a subagent from the Subagents panel (hover menu + confirmation modal)
- **changed**: after creating a subagent the Design Studio reloads on the new subagent; after deleting one it reloads on the parent

# 1.40.14
- **added**: the management of MCP servers and tools has been extracted from the AI Prompt action into a reusable section, so the other LLM actions can adopt it as it is
- **added**: a Native Tools catalog listing the MCP servers provided by Tiledesk, each one showing its description and the tools currently active on it
- **changed**: the MCP dialogs have been redesigned around a single consistent frame, with tooltips on every button and a Close button in the footer; a server is now attached to the prompt with an explicit button that becomes "Detach tools" once added, and it can be edited only once attached
- **added**: a popup listing all the tools of a server with select and deselect all, reachable both from the servers list and from the server detail, where the selected ones are also summarised at a glance
- **changed**: the tool selection is saved only on the action and never alters the shared MCP integration, and it is remembered per action and per server: detaching and re-attaching a server, closing the dialog or reloading the page no longer loses the chosen tools
- **bug fix**: several fixes to the MCP interface — authentication is now honoured while discovering the tools of a server, the custom headers section is reachable again, some sizing glitches have been corrected and the missing italian translations have been added
- **added**: new Gemini Agent Platform provider in the model selector of the Ask KB, AI Prompt and AI Condition actions; its models are read from the provider configured in the project integrations and are listed per server, so the action always runs on the server the model was chosen from
- **changed**: the model selector is faster and more accurate — every provider is loaded in one go instead of one at a time, providers are grouped under their full name instead of their internal one, and a model offered by more than one provider no longer selects the wrong entry
- **changed**: the default fallback block no longer accepts actions when it is empty — nothing can be dropped into it and both the "Add action" button and the empty-block message are hidden; chatbots that still keep a reply inside the default fallback are untouched and remain fully editable
- **changed**: in the release history the "Restore" button is now "Re-publish", with a tooltip clarifying that it puts that version back online without changing the chatbot you are currently editing
- **added**: a reference document describing the condition grammar the Design Studio emits, for the runtime and the LLM that have to evaluate it
- **changed**: authentication persistence setting added to the design studio configuration, and the application startup no longer loads unused interface components
- **added**: connector plugin pattern — an installed connector microservice's catalog (`GET /api/manifest`) now drives the flow-builder action palette. A connector action is authored as a normal block but **persists as an ordinary `webrequestv2` action plus a `_tdConnectorRef` marker**, so the chatbot runtime executes it with zero core changes; adding a new connector needs no further design-studio work — it only has to be installed (an integration record with a `baseUrl`) and serve a valid manifest
- **added**: per-connector palette grouping — each installed connector gets an expandable palette row opening a flyout, split into per-service sections driven by the manifest `groups[]` table (display name, icon and sort order resolved from the manifest; unknown group ids fall back to a title-cased label and the connector icon). A failed manifest fetch is skipped and never breaks the palette
- **added**: connector triggers configured from the webhook detail sidebar — explicit select + "Add" button, per-service option groups, the connected account shown with a "Change account" action, and a dedicated OAuth authentication row (`cds-connector-auth-row`)
- **added**: connector `/dev` mirroring for triggers, armed and disarmed when Test It Out is opened and closed
- **added**: isolated Karma test setup for the connector folder and for unit specs (`ng test --configuration connector`), with `src/test.connector.ts`, `src/test.units.ts` and dedicated tsconfigs, so these specs run independently of the pre-existing broken ones
- **changed**: `cds-action-description` now receives the whole action (`[actionSelected]`), so a connector block renders the connector's own name and icon instead of the generic web-request label
- **changed**: a `webrequestv2` block carrying a `_tdConnectorRef` renders the connector's required-input summary (`cds-action-connector`) instead of the generic web-request preview


# 1.40.13
- **added**: new AI models — Cohere Command A+ (05-2026), Gemini (3.6 Flash, 3.5 Flash/Flash-Lite, Omni Flash Preview, 3.1 Pro Preview, 3.1 Flash Live Preview, 3 Flash Preview, 2.5 Pro), Claude (Opus 5, Sonnet 5, Fable 5, Opus 4.8, Opus 4.7), Groq (Llama Prompt Guard 2 86M/22M, Qwen3.6-27B, OpenAI Safety GPT-OSS 20B), Deepseek v4 Flash/Pro, OpenAI Gpt-5.6 Sol/Terra/Luna
- **changed**: updated AI model configs — corrected max_output_tokens (Gemini/Cohere/Claude/Groq), enabled reasoning where applicable (e.g. Command A+, Gemini-pro), fixed Groq model ids/names (Llama Prompt Guard, Llama/Gemma/Qwen labels), deactivated outdated models (Claude Opus/Sonnet 4.0, some Groq/OpenAI entries, Gemini image variants)

# 1.40.12
- **bug fix**: a reply filter could stop the flow on its block. The V2 filter editor offered all 38 operators, but reply filters are evaluated server-side on the `conditions` AST with V1 semantics — the 22 V2-only operators (`exists`, dates, arrays, lengths, …) are not interpretable there. The reply filter picker is now restricted to the 16 operators the server evaluates (`OPERATORS_LIST_REPLY_FILTER`, derived at runtime from `TYPE_OPERATOR` so it stays in sync), while the JSON Condition V2 **action** keeps all 38 — the `when` contract applies to the action only, not to message filters. Filters already saved with an unsupported operator are left untouched and flagged with a warning in the editor
- **added**: the **Publish** button is now disabled while the chatbot is being saved, showing a spinner + "Saving..." — a new root `SavingStateService` counts the in-flight saves (flow via `opsUpdate`, canvas notes via `NoteService`) and both the header button and the one inside the publish panel react to it, so a release can no longer be created from a state that is not persisted yet
- **bug fix**: double-clicking Publish inside the panel no longer fires two publish requests (`PUBLISH_PENDING` is now part of the button's disabled state)
- **changed**: the AI actions no longer re-fetch the same data per instance — the `integration`, `integration/name/ollama`, `integration/name/vllm` and `kb/namespace/all` GETs are now cached in `ProjectService`/`OpenaiService` through a new `HttpMemoCache` (in-flight dedup + short TTL, invalidated on `saveIntegration` and on project change). A canvas with N Ask KB / AI Prompt / AI Condition actions now issues 1 request per endpoint instead of N
- **changed**: removed the duplicated `/integration` GET in the AI Prompt action and the dead `getIntegrationByName`/`getIntegrations` copies in AI Prompt and AI Condition, now using the shared util
- **bug fix**: the MCP servers array is copied instead of referenced, so the MCP dialogs can no longer mutate the shared integration payload
- **added**: context-aware action menu for subagents — **Invoke subagent** (`replacebotv4`) is offered only OUTSIDE a subagent, **Return to parent agent** (`returnstack`) only INSIDE one, via a new declarative `subagent_visibility: 'only' | 'never'` flag in `ACTIONS_LIST` applied to both the side panel and the in-block "+ Add action" menu; filters the menu only, existing flows keep rendering their actions
- **bug fix**: inside a subagent the action menu was empty — no action declares `'subagent'` among its `chatbot_types`, so `checkIfActionIsInChatbotType` disabled all of them; the subtype is now normalized to `chatbot` via a new `resolveChatbotSubtype`
- **changed**: **Return to parent agent** (`returnstack`) is now rendered as a terminal pill block — icon + fixed label, incoming connector only, no outgoing "next block" connector (cleared on the intent and skipped on reload); the pill hides the block header, the actions list and "+ Add action", and keeps only the delete control
- **changed**: `returnstack` uses its own icon (`icons/stacks.svg`), no longer shared with **Connect block**
- **bug fix**: moving an action between two blocks did not notify the source block (dead code after `return` in `moveActionBetweenDifferentIntents`), which did not re-render until reload
- **bug fix**: `CDSActionList.DOC.ReturnStack.IMAGE` pointed to the Replace-bot screenshot
- **added**: Web Request action — Postman-like body editor: first selector (none / form-data / raw) and, when raw, a second selector for the sub-type (text / JavaScript / JSON / HTML / XML)
- **added**: live body validator per raw sub-type (JSON, XML, JavaScript) with a discreet, non-blocking inline alert that ignores `{{...}}` placeholders
- **bug-fix**: the body validation alert now shows for invalid raw bodies (previously hidden by a wrong template guard)
- **changed**: additive & backward-compatible model — new optional `rawType` field and `raw` value for `bodyType`; existing web request actions (none/json/form-data) are read and saved unchanged. New `raw` actions require matching engine support in DirWebRequestV2

# 1.40.11
- **added**: added new google models

# 1.40.10
- **added**: added documentation image and guide link to the Data Table action tooltip
- **bug-fix**: show the divider only when the filter conditions section is visible in the Data Table action
- **changed**: cds-config-*.json assets are now published under /environments/real_data

# 1.40.9
- **added**: reusable `cds-mcp-tools` component + shared `McpService` and canonical MCP model (`mcp.model.ts`) — MCP servers/tools management extracted from the AI Prompt action and importable by other LLM actions
- **added**: "more" popup listing ALL of a server's tools (descending order) with select/deselect-all
- **changed**: MCP dialogs restyled and aligned to one frame — "Server MCP" and "Native Tools" (ex "Tiledesk Tools") with title + subtitle, status/native badges turned into icons, standardized header/footer, "Manage MCP tools" button moved into the section header
- **changed**: MCP tool selection is saved ONLY on the action (`action.servers[]`) and never modifies the MCP integration; adding a server pre-selects no tools
- **changed**: persisted `action.servers[]` normalized — `native` always present, `id` only for native servers, `tools` as an array of names
- **bug fix**: custom headers are now forwarded to the `/mcp/tools` discovery call, so the backend can authenticate during the tool scan
- **bug fix**: reactivated the Custom Headers section in the Add/Edit MCP Server dialog (was hidden)
- **added**: native Tiledesk MCP servers (catalog `/mcp/native`) + OAuth 2.0 config for MCP servers in the AI Prompt action
- **changed**: MCP tools handled as `string[]` with name normalization (legacy `{ name }[]` still supported)
- **changed**: hidden the legacy **Condition** and **Condition w/ else** actions from the menu (`status: 'inactive'`) — not addable to new flows, existing agents keep working

# 1.40.8
- **changed**: JSON Condition **V2** action now persists ONLY the `when` expression (the `groups` AST is emptied in the saved payload); on open, the editor rebuilds the AST from `when` via a new `when → groups` parser. V1 keeps persisting only `groups` — the two versions stay fully distinct and V1 backward-compatible
- **added**: `when → groups` parser (`parseWhenToGroups`, inverse of the serializer) in utils-condition, with round-trip tests (serialize∘parse preserves `when`); reply V2 filters instead keep both `conditions` + `when` (direct round-trip, no reconstruction)
- **added**: new JSON Condition **V2** action (`jsoncondition2`) as a separate action with its own editor (`base-filter2`/`base-condition-row2`) and a dedicated V2 operator catalog; the legacy JSON Condition (V1) is left completely unchanged for full backward compatibility
- **added**: new V2 filter editor (`filter2`) in the reply actions — applied only to NEW filters; existing (legacy) filters keep the old editor (`appdashboard-filter`) via `isLegacyFilter` routing, so agents already created with V1 conditions/filters keep working unchanged
- **added**: serialization of the condition `groups` AST into a single LLM-friendly `when` expression string (utils-condition)
- **added**: multi-line tooltip for the "Attribute name" syntax help
- **changed**: action model with `ActionJsonCondition2` and optional `when`/`version` markers on `Expression` (never set for legacy → V1 payloads byte-identical)

# 1.40.7
- **bug fix**: Ask KB with "Use Knowledge Base name": editing the KB name / inserting a parameter no longer saves "[object FocusEvent]"

# 1.40.6
- **bug fix**: change env

# 1.40.3-rc15
- **changed**: the Subagents panel is shown also inside a subagent, listing the parent chatbot (first, highlighted) and the sibling subagents, with the current agent highlighted
- **changed**: subagents and the parent chatbot open in the same browser tab
- **changed**: inside a subagent the "+ New subagent" button and the Sub Agent action are hidden
- **bug fix**: fixed the subagent/parent navigation links (hash route ending with /blocks)

# 1.40.3-rc14
- **changed**: inside a subagent the Subagents side panel (and its Blocks/Subagents tabs) is hidden, along with the Sub Agent action
- **changed**: the "+ New subagent" button moved right below the "Search a subagent" input in the Subagents panel

# 1.40.3-rc13 
- **changed**: subagents are handled like standard chatbots in the Design Studio (all chatbot actions/components enabled)
- **bug fix**: opening a subagent showed an empty actions panel, preventing editing of its flow
- **changed**: the Sub Agent action is not available inside a subagent
- **added**: Subagents side panel with Blocks/Subagents tabs, listing the subagents connected to the chatbot (each opens its detail in a new tab)
- **added**: create a new subagent from the Subagents panel (blocking modal, saved via faq_kb)
- **changed**: Sub Agent action "Choose an Agent" now lists only the subagents connected to the chatbot
- **changed**: Sub Agent detail panel now fills the panel height like the other actions
- **bug fix**: Sub Agent action Success/Else (if/else) connectors were not rendered on the canvas
- **changed**: minimalist scrollbars across action detail panels and the left Blocks/Subagents panels

# 1.40.3-rc12
- **added**: ability to select a department after agent Handoff

# 1.40.3-rc11
- **bug fix**: restore customHeaders

# 1.40.3-rc10
- **added**: added server mcp native tiledesk

# 1.40.3-rc9
- **changed**: actions are reordered only by dragging the drag handle; dragging anywhere else on an action moves the whole block

# 1.40.3-rc8
- **changed**: no operator preset when opening a Custom Attribute condition; "Apply Condition" stays disabled until an operator is selected
- **added**: info icon next to "Attribute name" with a tooltip explaining the attribute syntax (array indexes, nested properties)
- **added**: "Learn more" link to the JSON Condition guide in the Condition and Condition w/ else action info popups
- **added**: JSON Condition action documentation page

# 1.40.3-rc7
- **added**: json condition "when" grammar reference doc (for chatbot prompt)
- **bug fix**: json condition crash with legacy/new action format (safe operator & operand render)
- **bug fix**: avoid page-reload dialog while the widget test simulator is open
- **bug fix**: keep the widget iframe alive on tab inactivity (prevent Chrome freeze/discard reload)

# 1.40.3-rc6
- **changed**: refatoring action conditions

# 1.40.3-rc5
- **bug fix**: bug fix env

# 1.40.3-rc4
- **bug fix**: bug fix on preview ai prompt and ask kb with vllm model set

# 1.40.3-rc3
- **bug fix**: integrate customHeaders and auth in "tools" paylosd

# 1.40.3-rc2
- **bug fix**: vllmServer

# 1.40.3-rc1
- **bug fix**: added vllm url in vllm models

# 1.40.1-rc9
- **changed**: filter voice provider list based on chatbot subtype (chatbot: elevenlabs only, voice twilio: twilio and openai only)
- **bug fix**: voice settings initialization - removed duplicated logic

# 1.40.1-rc8
- **changed**: set parameters to hide favicon and site URL in  action reply URL preview
- **changed**: action preview in reply url preview
- **bug fix**: vllm list
- **bug fix**: drag intent when connector is contract

# 1.40.1-rc7
- **added**: OAuth 2.0 Flow in MCP server authentication (Client ID, Client Secret, Redirect URL, Scope)

# 1.40.1-rc6
- **bug fix**: retrocompatibility jsonCondition

# 1.40.1-rc5
- **changed**: refactoring jsonCondition. added "when"

# 1.40.1-rc4
- **changed**: display Custom Headers in MCP server

# 1.40.1-rc3
- **changed**: added tag "BETA"

# 1.40.1-rc2
- **bug fix**: bug fix css panel detail action data table

# 1.40.1-rc1
- **added**: added action "data-table"

# 1.40.0
- **added**: added voice reply and settings in chatbot to allow voice conversational experience 

# 1.39.45
- **changed**: updated url preview, added displayed fields

# 1.39.44
- **changed**: set custom attribute in JSON sources in URL preview in action reply

# 1.39.43
- **added**: added "use cache" and "use_hyde" to the ask KB keys: use_hyde and use_cache
- **added**: added url preview in action reply

# 1.39.42
- **changed**: updated ai_models

# 1.39.41
- **bug fix**: fixed an error in the "Add to Knowledge Base" action: information was not saved.

# 1.39.40
- **added**: added PINECONE_RERANKING in environment to set reranking

# 1.39.39
- **bug-fix**: set minimum tokens when unchecking "Get contents sources"
- **changed**: updated ai_models

# 1.39.39-rc2
- **added**: added PINECONE_RERANKING in environment to set reranking

# 1.39.39-rc1
- **bug-fix**: set minimum tokens when unchecking "Get contents sources"
- **changed**: updated ai_models

# 1.39.38 
- **bug fix**: change setModel in ai-condition and ai-prompt actions to keep maxtoken value set as it was initially

# 1.39.38-rc1 
- **bug-fix**: changed setModel in the ai-condition and ai-prompt actions to retain the maxtoken value

# 1.39.37  

# 1.39.37-rc1 
- **changed**: In the "Flow log" action, sort error types with icons and colors in the select box.
- **changed**: Removed the "Chatgpt task" action from the list of actions. If already used, add the "deprecated" tag.
- **bug-fix**: Modified the ability to drag an action outside the intent block.
- **bug-fix**: Modified CSS for actions with AI Settings.

# 1.39.36 

# 1.39.36-rc1
- **added**: added parameter to enable/disable rules management 

# 1.39.35-rc1 
- **changed**: hide the "rules" button if there are no "rules" set
- **changed**: updated AI models

# 1.39.35

# 1.39.34-rc2 
- **bug-fix**: Removed "manage kb" from webhook detail panel
- **bug-fix**: in action Ask KB shows the selected template's default value and max-token
- **bug-fix**: when I change the text of an ask kb action I lose the value of the selected kb

# 1.39.34-rc1
- **bug-fix**: action blind trasfer not display voice commands

# 1.39.33-rc4
- **bug-fix**: renamed onClickControl to onActionControl in intent.component

# 1.39.33-rc3
- **bug-fix**: The action detail panel closes when an action is modified

# 1.39.33-rc2
- **changed**: replaced "Tag" with "Label"

# 1.39.33-rc1
- **changed**: update and refactoring cds-action-json-condition

# 1.39.33

# 1.39.32-rc1
- **bug-fix**: GptTask Preview broken
- **bug-fix**: Condition blocks not saved when changing Boolean operators
- **bug-fix**: OpenAI models present in the select even if they are missing from the environment variable

# 1.39.32

# 1.39.29-rc9
- **bug-fix**: Bug fixed in selecting and refreshing MCP server tools.
- **bug-fix**: Css changes to the preview of selected tools.

# 1.39.29-rc8
- **changed**: Updated and refactored the cds-intent and cds-connector-in components to improve performance

# 1.39.29-rc7
- **bug-fix**: Set retro compatibility between onActionUpdate and onUpdateAndSaveAction in CdsIntentComponent

# 1.39.29-rc6
- **changed**: Updated and refactored the cds-intent and cds-connector components to improve performance

# 1.39.29-rc5
- - **added**: added tag to action ask kb and action create kb

# 1.39.29-rc4
- **bug-fix**: eliminated AAAAAA

# 1.39.29-rc3
- **changed**: changed the position of the cds-note-controls panel


# 1.39.29-rc2
- **Added**: aggiunta la possibilità di inserire tag nella action ask KB e nella action create KB


# 1.39.30
- **Modified**: Changed the position of the cds-note-controls panel
- **Added**: Added a note title to the rectangle note
- **Modified**: Removed the note border in the rectangle note
- **Modified**: Disabled the maximum height on rectangle note and set a minimum size
- **Bug Fix**: Fixed an issue with resizing rectangle note. The corner opposite the one being dragged now remains locked.
- **Bug Fix**: Fixed horizontal resizing of text notes; eliminated flickering.
- **changed**: show MCP server in alphabetical order
- **changed**: show MCP tools in alphabetical order
- **changed**: Manage saving and refreshing MCP tools better
- **changed**: change the color of the badges in the list models
- **changed**: change the cursor to the selected MCP tools, and the text from "Chose..." to "Manage MCP Tools"

# 1.39.29-rc1
- **bug-fix**: Fixed bug with Knowledge Base selection with "use KB name" checked

# 1.39.28-rc4
- **bug-fixed**: Fixed image loading bug with new API

# 1.39.28-rc3
- **added**: Added a note title to the note rectangle
- **changed**: Removed the note border in rectangle notes
- **changed**: Disabled the maximum height on rectangles and set a minimum size
- **bug-fixed**: Fixed the issue with resizing rectangle notes. The corner opposite the one being dragged now remains locked.
- **bug-fixed**: Fixed the horizontal resizing of text notes; eliminated flickering.


# 1.39.28-rc2 
- **bug-fix**: filtered LLM templates based on those present in the environment file
- **bug-fix**: fixed bug on GptTask action in prompt preview
- **bug-fix**: enabled saving when changing the "OR / AND" operator filter

# 1.39.28-rc1
- **changed**: refactoring of cds-canvas and cds-intent components

# 1.39.27
- **changed**: API for upload a file/images


# 1.39.27-rc1
- **added**: added reasoning in AI Prompt action

# 1.39.26
- **added**: added iteration action

# 1.39.26-rc1
- **bug-fix**: sort attribute list in Variable List Component
- **bug-fix**: change the "use kb name" field to 2 lines
- **bug-fix**: the selected model is red even when the api is set
- **changed**: change the AI ​​settings preview

# 1.39.25-rc2
- **bug-fix**: Fixed a filter error when selecting a KB.
- **bug-fix**: Fixed an error when setting the re-ranking multiplier when setting "use KB name."
- **changed**: Set the "Max chunks for re-ranking" to 100.

# 1.39.25-rc1
- **changed**: updated MCP server, added "tools" selection for each server

# 1.39.25

# 1.39.24-rc11
- **changed**: minor updates on API for upload a file/chatbot avatar

# 1.39.24-rc10
- **added**: added tools MCP server

# 1.39.24-rc9
- **changed**: API for upload a file/chatbot avatar

# 1.39.24-rc8
- **added**: Add text: Total retrieved chunks for re-ranking: x
- **changed**: Merge chunk limit, re-ranking, and multiplier into a single block
- **changed**: In the settings, replace the token icon and add badges in place of the pipe
- **changed**: Add the type (H/S) hybrid or semantic, next to the name

# 1.39.24-rc7
- **bug-fixed**: fix regression in action menu that doesn't allow deleting an action

# 1.39.24-rc6
- **bug-fixed**: Fixed max_output_tokens error
- **bug-fixed**: Handles have been added to the vertices of the rectangle note
- **changed**: Disabled the 100x100px non-clickable stage area (tds-drag-drawer).
- **bug-fixed**: Disabled the note-controls menu when it is transparent
- **bug-fixed**: Restored the ability to open the note detail when clicking on the note, except for the video note
- **changed**: When I try to change the color, the note detail panel closes
- **bug-fixed**: The video note resize is not smooth

# 1.39.24-rc5
- **changed**: Updated format-number with browser language formatting
- **changed**: Edit AI preview settings: replace text with icons

# 1.39.24-rc4
- **changed**: Set the default max-token value to 10000
- **added**: Added reranking multiplier

# 1.39.24-rc3
- **added**: Intercepted Chrome background throttling / standby to refresh the page
- **bug-fix**: The textarea does not save text if the length is zero. so, it does not save empty text.
- **bug-fix**: After hiding a connector I change the recipient (the block at the top) the connector reappears.

# 1.39.24-rc2
- **changed**: note: change default colors
- **changed**: note: store the last colors in the LS
- **added**: note: add the same intent menu to notebooks
- **changed**: note: limit uploads to images and GIFs only
- **added**: note: allow uploading videos from links

# 1.39.24-rc1

- **bug-fix**: deleted duplicate AI model chatGPT 5.2
- **bug-fix**: the red dot remains but the publish button disappears if it is a webhook
- **changed**: added text and links in reranking: Improve the accuracy of your answers
- **changed**: web Request does not show output attributes in the stage preview
- **changed**: change attribute preview in the AI ​​settings panel
- **bug-fix**: show and save system context textarea in askgpt-v2
- **changed**: 10K token minimo (dipende dai modelli)

# 1.39.23

# 1.39.23-rc7
- **changed**: Refactored state management for expansion panels in cds-action-askgpt-v2 component. Introduced separate states for chunks and AI settings panels to improve UI responsiveness and maintainability
- **changed**: Updated ACTIONS_LIST in utils-actions.ts to ensure consistent formatting and include additional chatbot types for FLOW_LOG action

# 1.39.23-rc6
- **added**: Support rectangle
- **bug-fix**: Support border thickness
- **bug-fix**: Fix the bug that prevents text color from being saved
- **added**: Add submenus with various note types
- **added**: Drag-and-drop insertion
- **added**: Support image type
- **added**: Support video type
- **bug-fix**: As soon as the text note is inserted, it should immediately allow you to write with focus on the text
- **bug-fix**: Centering doesn't work in the block

# 1.39.23-rc5
- **added**: added sortedItems in selection intent

# 1.39.23-rc4
- **added**: showed connectors-in only if they are contract connectors

# 1.39.23-rc3
- **changed**: changed connector-in to only display the list of contracted connector-in to the input
- **added**: added go to block in panel intent detail;
- **added**: added multi rows in url iframe;

# 1.39.23-rc1
- **added**: added connector-in-menu to display the list of blocks connected to the input
- **added**: added menu on contract-connector to reset connector and move on connector

# 1.39.23
- **bug-fix**: deleted duplicate AI model chatGPT 5.2

# 1.39.22
- **changed**: sorted the list of Intents in alphabetical order
- **added**: added the LLM model gpt-5.2
- **bug-fix**: Fixed bug when changing the height of iframe

# 1.39.21
- **added**: added the LLM model gpt-5.2

# 1.39.20
- **bug-fix**: sorted the list of intents in the intent selection select

# 1.39.19
- **bug-fix**: bug fix for PDF template selection in WhatsApp send action

# 1.39.19-rc12 
- **added**: added tag-replyto in mode preview ai condition and ask kb
- **bug-fix**: change link "learn more" ai condition


# 1.39.19-rc10 
- **changed**: Intent block title hidden if "untitled"
- **changed**: Form button and question button hidden if empty
- **changed**: Block style changed if the chatbot is new after December 19, 2025 (while maintaining backwards compatibility)
- **changed**: If the chatbot is new, only one action per intent

# 1.39.19-rc9
- **bug-fix**: sorted the listOfIntents in the intent selection select

# 1.39.19-rc8
- **bug-fix**: do not automatically set TTS_VOICE_LANGUAGE for elevenlabs voiceProvider
- **bug-fix**: reset STT_MODEL and TTS_MODEL while switching from/to elevenlabs/openai for voiceSettings

# 1.39.19-rc6
- **bug-fix**: minor fix on TTS_VOICE_LANGUAGE for elevenlabs voiceProvider

# 1.39.19-rc5
- **bug-fix**: "TTS_VOICE_LANGUAGE" while selecting TTS_VOICE_NAME for elevenlabs voiceProvider

# 1.39.19-rc4
- **bug-fix**: bug fix for PDF template selection in WhatsApp send action

# 1.39.19-rc3
- **added**: added settings summary in AI action templates and all actions with AISEttings
- **added**: added tag-replyto in mode preview
- **added**: added badge on publish button

# 1.39.19-rc2
- **added**: Added badge to count messages arriving in the widget-loq when the panel is closed
- **changed**: intent block title hidden if "untitled"
- **changed**: hidden form button and question button if they are empty 
- **added**: added badge to count messages arriving in the widget-loq when the panel is closed

# 1.39.19-rc1
- **added**: description on elevenlabs voices 

# 1.39.18
- **bug-fix**: Fixed display of iframe URL in action playback

# 1.39.18-rc2
- **bug-fix**: css bug fix content-frame

# 1.39.18-rc1
- **bug-fix**: fixed handling of iframe URL in action replay

# 1.39.17
- **added**: added the ability to put notes on the stage

# 1.39.16
- **added**: pipe find to show namespace name in action ask-kb-v2
- **bug-fix**: show 'Re-ranking' option in action ask-kb-v2

# 1.39.15
- **bug-fix**: cannot able to update key or value in action lead_update

# 1.39.15-rc3
- **bug-fix**: update resizing note

# 1.39.15-rc2
- **bug-fix**: cannot update the key or delete an item in action lead_update

# 1.39.15-rc1
- **bug-fix**: cannot able to update key or value in action lead_update

# 1.39.14

# 1.39.14-rc5
- **added**: added gemini-3-pro-preview, claude-sonnet-4-5, claude-haiku-4-5, claude-opus-4-5, claude-opus-4-1

# 1.39.14-rc4
- **changed**: added rotation and horizontal scaling to the notes component

# 1.39.14-rc3
- **added**: added notes component

# 1.39.14-rc2
- **bug-fix**: added the "globals" variables created in the DS to the variable list
- **changed**: open the Intent panel details by clicking on "start intent"
- **bug-fix**: drag intent "start action"
- **added**: added ai-modules gpt-5.1, gemini-3-pro-preview, gemini-3-pro-image-preview
- **bug-fix**: fixed an error when searching for parameters for "voice" chatbot_type
- **bug-fix**: changed knwoledge to knowledge 

# 1.39.14-rc1
- **bug-fix**: Text correction on replace AI agent
- **bug-fix**: Fixed error on fallback contract connector in connection creation, and error on contract error connector in connection creation in action AI condition
- **added**: Supportare rettangolo
- **bug-fixed**: Supportare spessore bordo
- **bug-fixed**: correggere il bug che non permette di salvare il colore del testo
- **added**: aggiungi submenu con le varie tipologie di note
- **added**: Inserimento con drag&drop
- **added**: Supportare tipo Immagine
- **added**: Supportare tipo Video
- **bug-fixed**:Appena inserita la Nota testo dovrebbe subito permetterti di scrivere con focus su testo
- **bug-fixed**: centra non funziona nel blocco
- **bug-fixed**: bug fixed text align
- **added**: added note

# 1.39.13
- **added**: implemented queue for connector rendering management
- **bug-fixed**: set Id Contract Connector
- **changed**: changed label "Add MCP tools"

# 1.39.12
- **added**: added MCP server in ai-prompt

# 1.39.11

# 1.39.10
- **bug-fix**: The contracted connector was not defined and the empty connector was not visible in the askgpt-v2 action.
- **bug-fix**: Ctr-z is enabled in the text area when creating a new MCP server.

# 1.39.9-rc16:
- **bug-fix**: Updated MCP tools in the ai-prompt action when another ai-prompt action is selected

# 1.39.9-rc15:
- **bug-fix**: The contracted connector was not defined and the empty connector was not visible in the AI-prompt, ai-condition, askgpt-v2 action.
- **bug-fix**: Dragging issue with the "start" intent.
- **bug-fix**: The namespace or action ID is now displayed correctly based on the namespaceAsName flag (true/false).
- **bug-fix**: Ctr-z is enabled in the text area when creating a new MCP server.

# 1.39.9-rc14:
- **bug-fix**: contract connector undefined and connector empty hidden on action ai prompt
- **bug-fix**: drag on start intent
- **bug-fix**: show namespace or id action if namespaceAsName is true or false
- **bug-fix**: set focus on textarea when create new server MCP

# 1.39.9-rc13:
- **bug-fix**: bug-fix css in mcp-servers-grid 

# 1.39.9-rc12:
- **bug-fix**: renamed "selected Mcp Servers"

# 1.39.9-rc11:
- **changed** updated css mcp servers

# 1.39.9-rc10:
- **changed** updated mcp servers in action ai-prompt

# 1.39.9-rc9:
- **added**: added mcp servers in action ai-prompt
- **added**: added Save/Update MCP Server in integration
- **added**: retry system for rendering connectors with slow connections


# 1.39.9-rc8:
- **bug-fix**: renamed function onUpdateAndSaveAction in onActionUpdate
- **bug-fix**: added check on intent undefined

# 1.39.9-rc7:
- **added**: added action iteration in webhook

# 1.39.9-rc6:
- **bug-fix**: bug fix changed name attributes assignOutputTo
- **bug-fix**: bug fix css on block-connector and start-content

# 1.39.9-rc5:
- **changed**: added "item" attribute
- **bug-fix**: css bug fixed

# 1.39.9-rc4:
- **added**: added interation action

# 1.39.9-rc3:
- **bug-fix**: set result.hybrid on undefined
- **bug-fix**: bug fix overflow preview-container-extended
- **bug-fix**: set generate with llm_model_selected.modelName
- **bug-fix**: undefined.url
- **bug-fix**: on preview ask kb
- **bug-fix**: max-height text area
- **changed**: changed max_tokens_context in max_output_tokens and update openai values

# 1.39.9-rc2:
- **added**: set default model
- **changed**: replaced the textarea with a select in the model selection
- **changed**: changed token display by adding k for thousands
- **changed**: editable max token field
- **added**: added max_token and min_token parameters for each model

# 1.39.9-rc1:
- **added**: added vLLM model integration
- **bug-fixed**: The contracted connector was not defined and the empty connector was not visible in the askgpt-v2 action.
- **bug-fixed**: Ctr-z is enabled in the text area when creating a new MCP server.

# 1.39.9 

# 1.39.8

# 1.39.8-rc1:
- **changed**: set max_tokens from 8192 to 100000 only for gpt-5 model
- **added**: added css for temperature disabled when gpt-5 is the selected model 
- **added**: set max_token when change model

# 1.39.7
- **changed**: set max_tokens from 8192 to 100000 only for gpt-5 model
- **added**: added css for temperature disabled when gpt-5 is the selected model 
- **added**: set max_token when change model


# 1.39.6
- **changed**: set max_tokens from 8192 to 100000

# 1.39.6
- **changed**: set max_tokens from 8192 to 100000

# 1.39.5
- **bug-fixed**: added gpt-5 in aiModels env
- **added**: added a temperature filter if the model is gpt-5

# 1.39.4

# 1.39.3
- **bug-fixed**: added filter status "active" in generateLlmModels

# 1.39.3-rc1
- **bug-fix**: added filter status "active" in generateLlmModels

# 1.39.2-rc3
- **changed**: changed select llm model in askgpt-v2
- **changed**: moved common functions between ai-prompt, ai-condition and askgpt-v2 actions in utils-llm-model
- **added**: skip_unanswered and reranking in AskKbv2 

# 1.39.2-rc2
- **bug-fix**: bug fix ai-condition and ai-prompt

# 1.39.2

# 1.39.1

# 1.39.0

# 1.39.0-rc26
- **bug-fixed**: css ai-condition fixed bug with long text in preview

# 1.39.0-rc25
- **changed**: change css tag "new", "beta"
- **bug-fixed**: disable scroll on preview button in ai-prompt
- **bug-fixed**: css ai-condition

# 1.39.0-rc24
- **changed**: set isLiquidjs to false in web request from data

# 1.39.0-rc23

# 1.39.0-rc22
- **changed**: disabled badge "NEW" on "replaceAIAgent", "AddKBContent", "FlowLog"

# 1.39.0-rc21
- **added**: changed the selection of LLM and model to only one select in ai-condition
- **bug-fixed**: fixed prompt saving error in "ai-condoition"
- **changed**: graphical changes in the "ai-condition" action preview

# 1.39.0-rc20

# 1.39.0-rc19
- **added**: noMatch for action DTMF_Form for voice bot

# 1.39.0-rc18
- **bug-fixed**: new order, openai and ollama never red

# 1.39.0-rc17
- **bug-fixed**: added catch (error) in getElevenLabsVoices and getElevenLabsModels

# 1.39.0-rc16
- **bug-fixed**: Fixed save prompt error

# 1.39.0-rc15
- **added**: Added text area with autocomplete in LLM model selection

# 1.39.0-rc14
- **changed**: changed the selection of LLM and model to only one select

# 1.39.0-rc12
- **changed**: added default intructions value "User said: {{lastUserText}}"

# 1.39.0-rc11
- **added**: deprecation message and badge status. GPT Task action set as deprecated

# 1.39.0-rc10
- **bug-fixed**: on Action AI-prompt, if I add a variable to the model, it doesn't save correctly.

# 1.39.0-rc9
- **bug-fixed**: fixed bug new connector in action ai-condition 

# 1.39.0-rc8
- **bug-fixed**: fixed bugs in action ai-condition

# 1.39.0-rc7
- **added**: disabled property for mat-slider in ai-settings section

# 1.39.0-rc6
- **added**: added action ai-condition

# 1.39.0-rc5
- **added**: additionalText input property in cds-text component
- **added**: managed openai and ollama models for AiPrompt action
- **added**: name of selected namespace in AskKbv2 action
- **changed**: disabled action gpt_task
- **removed**: TYPE_GPT_MODEL in favour of OPENAI_MODEL

# 1.39.0-rc4
- **added**: gpt-5 models in AI Prompt action

# 1.39.0-rc3
- **changed**: set text charts limit to 10000
- **changed**: changed the name of JSON buttons to (JSON Buttons and JSON Carousel) and always show it

# 1.39.0-rc2
- **changed**: anyComponentStyle maximum error limit

# 1.39.0-rc1
- **changed**: added scroll button left and right on image gallery

# 1.38.5
- **changed**: update ai models

# 1.38.4
- **changed**: added left and right scroll button in image gallery

# 1.38.3
- **changed**: set text charts limit to 10000
- **changed**: changed the name of JSON buttons to (JSON Buttons and JSON Carousel) and always show it

# 1.38.2
- **changed**: ai models upgraded

# 1.38.2
- **changed**: ai models upgraded

# 1.38.1
- **changed**: Changed connector-width in 2px

# 1.38.0


# 1.38.0-rc20
- **added**: ability to manage Share_Items from BrandSrc

# 1.37.5
- **bug-fixed**: Voice menu compatibility patch if there is no subtype

# 1.38.0-rc19
- **bug-fixed**: Voice menu compatibility patch if there is no subtype

# 1.38.0-rc18
- **bug-fixed**: in setattribute update the size of the "value" field to 100,000

# 1.38.0-rc17
- **bug-fixed**: Changed the connector stroke width and color;

# 1.38.0-rc16
- **changed**: Changed the connector stroke width and color;
- **bug-fixed**: After the refresh, the label on the connectors is not displayed.
- **bug-fixed**: If I hide the connector and refresh I see the extended connector and the contracted one.

# 1.38.0-rc15
- **changed**:: change textarea limitCharsText (from 10.000 to 100.000) in system context cds-action-ai-prompt, system context cds-action-askgpt-v2, prompt cds-action-gpt-assistant, prompt cds-action-gpt-task;
- **changed**:: enabled hundreds separator for numeric characters in textarea.component


# 1.38.0-rc14
- **added**: Open KNB link in new tab in intent detail panel

# 1.38.0-rc13
- **bug-fixed**: when i drag and drop an action from the menu, if i go back to the actions menu bar without releasing the action, the submenu disappears
- **changed**: Insert the name of the selected KB as the first element in the "Ask KB" action.
- **bug-fixed**: Dragging the "Start" intent doesn't work on edges. The action detail shouldn't open when I drag and drop, but only when I click.

# 1.38.0-rc12
- **changed**: stand-by chatbot Patch that finds and fixes all broken buttons

# 1.38.0-rc11
- **added**: added chatbot Patch that finds and fixes all broken buttons

# 1.38.0-rc10
- **bug-fixed**: css ng-select-opened
- **bug-fixed**: enabled variable list userDefined
- **bug-fixed**: button is too far from the Examples in json buttons of action reply

# 1.38.0-rc9
- **added**: added load image from url in ds-action-reply-image
- **added**: fixed isLiquidjs in textarea

# 1.38.0-rc8
- **bug-fixed**: bug fixed: css gallery-json-select

# 1.38.0-rc7
- **added**: added models in json-gallery
- **bug-fixed**: bug fix edit button in action gallery

# 1.38.0-rc6
- **added**: added chatbot_type in utils variableList

# 1.38.0-rc5
- **added**: added image by url in action reply gallery

# 1.38.0-rc4
- **bug-fixed**: scss fix in action reply gallery

# 1.38.0-rc3
- **added**: json gallery in action reply gallery

# 1.38.0-rc2
- **changed**: refactoring intent component

# 1.38.0-rc1
- **bug-fixed**: broken connector and full dot when deleting a connector in an action reply

# 1.37.4
- **bug-fixed**: added models in json-gallery

# 1.37.3
- **changed**: enable/disable alpha slider in askkb-v2 action

# 1.37.2
- **bug-fixed**: delete webhook only when it is stopped

# 1.37.1

# 1.37.0-rc3
- **bug-fixed**: delete webhook only when it is stopped

# 1.37.0-rc2
- **bug-fixed**: widget-log: disabled collapse row; stop webhook log when click on the stage

# 1.37.0-rc1
- **changed**: Ask Kb type from 'text' to 'faq'

# 1.36.1
- **bug-fixed**: css bug fixed in widget-log 

# 1.36.0-rc7
- **bug-fixed**: css bug fixed in widget-log 

# 1.36.0-rc6
- **bug-fixed**: added width and height to previewModel images in action reply gallery
- **bug-fixed**: in widget-log added ellips on the row, row opening, fixed display for very long texts, added selectable text, graphic adjustments

# 1.36.0-rc5
- **changed**: added ellips in log lines in ds-widget-logs.component

# 1.36.0-rc4
- **bug-fixed**: all actions that contain block selection on true/false do not display connector on stage when create via action detail panel
- **bug-fixed**: about corrupted connectors with full dot but no connector on the stage
- **bug-fixed**: the webhook opens the detail also on drag, it should open it only on click

# 1.36.0-rc3
- **bug-fixed**: updated textarea value in action AI prompt

# 1.36.0-rc2
- **added**: voice preview player for elevenlabs voices for voice_twilio chatbot type

# 1.36.0-rc1
- **added**: support for elevenLabs voices for voice_twilio chatbot 

# 1.36.0
- **bug-fixed**: added width and height to previewModel images in action reply gallery
- **bug-fixed**: in widget-log added ellips on the row, row opening, fixed display for very long texts, added selectable text, graphic adjustments
- **changed**: added ellips in log lines in ds-widget-logs.component
- **bug-fixed**: all actions that contain block selection on true/false do not display connector on stage when create via action detail panel
- **bug-fixed**: about corrupted connectors with full dot but no connector on the stage
- **bug-fixed**: the webhook opens the detail also on drag, it should open it only on click

# 1.35.2
- **bug-fixed**: updated textarea value in action AI prompt

# 1.35.1

# 1.35.0-rc13
- **bug-fixed**: getWebhook only if block is "webhook"

# 1.35.0-rc12
- **bug-fixed**: show first log message via static service call

# 1.35.0-rc11
- **bug-fixed**: Start log of a chatbot or webhook
- **bug-fixed**: Stop and restart log on webhook regeneration

# 1.35.0-rc10
- **bug-fixed**: create a webhook when chatbot starts only if chatbot automation

# 1.35.0-rc9
- **bug-fixed**: enabled chunks_only check and pass chunks_only var in ActionAskGPTV2

# 1.35.0-rc8
- **bug-fixed**: enabled chunks_only check and pass chunks_only var in ActionAskGPTV2
- **added**: added findAndUpdateProperty TTS_MODEL and STT_MODEL in voice-settings

# 1.35.0-rc7
- **bug-fixed**: css chunks list in ActionAskGPTV2

# 1.35.0-rc6
- **added**: Show used chunks in ActionAskGPTV2

# 1.35.0-rc5
- **bug-fixed**: Changed action param "aplpha" to "alpha" in ActionAskGPTV2

# 1.35.0-rc4
- **bug-fixed**: Changed chunksOnly to chunks_only in ActionAskGPTV2
- **bug-fixed**: Create webhooks only when chatbotSubtype !== chatbot on startup.

# 1.35.0-rc3
- **added**: added "search only" parameter and filter on parameter in kb
- **changed**: in connector selection the connectable blocks are in alphabetical order (in go to block)
- **changed**: in replace AI agent the slug in brackets is added if it exists

# 1.35.0-rc2
- **changed**: New log level supported (native)
- **added**: Added to Flow Logs action the log level
- **added**: added to local storage the log panel status
- **bug-fixed**: the "start" color, changed back to white

# 1.35.0-rc1
- **added**: added webhook creation in intent component when webhook/copilot block is displayed
- **bug-fixed**: fixed bug on webhook stop/play to make it restart from first block to play


# 1.35.0


# 1.34.1
- **bug-fixed**: in AI prompt action, model must match value, now it matches label
- **changed**: hidden alpha limit slider in the ask gpt v2 action

# 1.34.0-rc6
- **bug-fixed**: Drag and drop on intent header not working
- **changed**: Fix CDS interface for Liquid on textarea
- **changed**: Highlighted log line needs to be lighter color

# 1.34.0-rc5
- **added**: Added alpha parameter on CDS in AI settings of ask kb
- **changed**: preview text in action set attribute truncated to 8 lines
- **added**: in each textarea with attributes button enabled, added 3 liquid buttons

# 1.34.0-rc4
- **bug-fixed**: in deleteWebhook changed the parameter passed in the call from chatbot_id to webhook_id
- **changed**: changed cursor icon in the header log panel
- **added**: added background color animation on log lines
- **changed**: changed follow log icons
- **bug-fixed**: when I press stop test the log does not close

# 1.34.0-rc3
- **bug-fixed**: fixed translation of AvailableToAgents
- **bug-fixed**: enabled resize on json buttons box
- **bug-fixed**: added "on" in: More on JSON buttons
- **bug-fixed**: fixed json buttons in preview action reply
- **added**: added summary to action add content to kb
- **changed**: intent title and highlighted border must be the same, without opacity
- **changed**: changed icon in action log

# 1.34.0-rc2
- **changed**: set default val "kb_chunks"

# 1.34.0-rc1
- **added**: "Chunks only" in action "ask knowledge base"

# 1.34.0

# 1.33.0-rc3
- **added**: TTS_VOICE_LANGUAGE to voice settings section

# 1.33.0-rc2
- **added**: set default chunks value

# 1.33.0-rc1
- **added**: added "Assign KB Chunks to" in action "ask knowledge base"

# 1.32.2
- **changed**: limit chunk to 40
- **added**: move position on start on "intent webhook"
- **bug-fixed**: restored VOICE_TWILIO in utils-actions
- **added**: added tooltip in log panel
- **bug-fixed**: Status 200 not displayed with newly created webhook
- **bug-fixed**: Labels ProductionURL/Development URL
- **changed**: Open Webhook detail in Large Mode
- **bug-fixed**: “Development webhook is currently turned off”: the first time you press start it doesn’t work
- **bug-fixed**: Fix margins on hover in History
- **bug-fixed**: Remove action Replace Bot from Webhook
- **bug-fixed**: Remove action Lead update from Webhook
- **bug-fixed**: Remove action Change Department from Webhook
- **bug-fixed**: Rename action Replace Bot to Replace AI Agent
- **bug-fixed**: Log highlight must flash even if you click on a log of the same block
- **bug-fixed**: On the webhook play you must also center the “start” of the webhook like other blocks (vertically)
- **bug-fixed**: changed padding-left in publish-history
- **added**: added animation log message
- **bug-fixed**: fixed z-index on "message url copied"
- **bug-fixed**: changed webhook labels
- **bug-fixed**: Removed "change department"
- **bug-fixed**: changed "Replace bot" to "Replace AI Agent”
- **changed**: replaced 'voice-twilio' with 'voice_twilio'
- **added**: Display a message on the Release History page when there are no versions
- **added**: ability to reset voice settings select options
- **bug-fixed**: cannot able to save voice settings if globals not exist yes
- **bug-fixed**: show all log messages
- **bug-fixed**: added border on intent selected when log is active
- **bug-fixed**: fixed cssbugs in panel log
- **bug-fixed**: minor fix on chatbot types
- **bug-fixed**: Check last repeated log in webhooks. To replicate, start a webhook, call it, then stop and play again. Last log of web response reappears.
- **bug-fixed**: Check first log in ai agents. The first log is “action reply terminated”, it seems that the first log is lost. Question of queue subscription timing?
- **bug-fixed**: Publish button disappeared in webhooks: you always see the dev url that should be visible only after pressing play and should disappear when you press stop.
- **bug-fixed**: Put separate production and dev urls in the webhook detail
- **bug-fixed**: If you press play on the webhook and then stop without calling it, the webhook block continues to flash
- **bug-fixed**: In the webhook detail use the default setting “wide” so that the entire url is visible
- **bug-fixed**: Widen the div of the dev url next to the start/stop and add a tooltip that says “Copy dev url” and after copying it replace “Text copied successfully” with “Dev url copied successfully”
- **bug-fixed**: Regenerate button must show alert that says “Warning, regenerating the webhook url the previous url will no longer be available”.
- **added**: voice settings tab into settings section to configure provider, voice, tts model and stt model (only for voice chatbot)


# 1.31.4
- **bug-fixed**: bug fixed textarea
- **bug-fixed**: hide connector icon
- **bug-fixed**: set attributes and select block in panel button reply  



# 1.32.0-rc13
- **changed**: limit chunk to 40
- **added**: move position on start on "intent webhook"

# 1.32.0-rc12
- **bug-fixed**: restored VOICE_TWILIO in utils-actions
- **added**: added tooltip in log panel

# 1.32.0-rc11
- **bug-fixed**: Status 200 not displayed with newly created webhook
- **bug-fixed**: Labels ProductionURL/Development URL
- **changed**: Open Webhook detail in Large Mode
- **bug-fixed**: “Development webhook is currently turned off”: the first time you press start it doesn’t work
- **bug-fixed**: Fix margins on hover in History
- **bug-fixed**: Remove action Replace Bot from Webhook
- **bug-fixed**: Remove action Lead update from Webhook
- **bug-fixed**: Remove action Change Department from Webhook
- **bug-fixed**: Rename action Replace Bot to Replace AI Agent
- **bug-fixed**: Log highlight must flash even if you click on a log of the same block
- **bug-fixed**: On the webhook play you must also center the “start” of the webhook like other blocks (vertically)

# 1.32.0-rc10
- **bug-fixed**: changed padding-left in publish-history

# 1.32.0-rc9
- **added**: added animation log message
- **bug-fixed**: fixed z-index on "message url copied"
- **bug-fixed**: changed webhook labels
- **bug-fixed**: Removed "change department"
- **bug-fixed**: changed "Replace bot" to "Replace AI Agent”

# 1.32.0-rc8
- **changed**: replaced 'voice-twilio' with 'voice_twilio'

# 1.32.0-rc7
- **added**: Display a message on the Release History page when there are no versions

# 1.32.0-rc6
- **added**: ability to reset voice settings select options
- **bug-fixed**: cannot able to save voice settings if globals not exist yes

# 1.32.0-rc5
- **bug-fixed**: show all log messages
- **bug-fixed**: added border on intent selected when log is active
- **bug-fixed**: fixed cssbugs in panel log

# 1.32.0-rc4

# 1.32.0-rc3
- **bug-fixed**: minor fix on chatbot types

# 1.32.0-rc2
- **bug-fixed**: Check last repeated log in webhooks. To replicate, start a webhook, call it, then stop and play again. Last log of web response reappears.
- **bug-fixed**: Check first log in ai agents. The first log is “action reply terminated”, it seems that the first log is lost. Question of queue subscription timing?
- **bug-fixed**: Publish button disappeared in webhooks: you always see the dev url that should be visible only after pressing play and should disappear when you press stop.
- **bug-fixed**: Put separate production and dev urls in the webhook detail
- **bug-fixed**: If you press play on the webhook and then stop without calling it, the webhook block continues to flash
- **bug-fixed**: In the webhook detail use the default setting “wide” so that the entire url is visible
- **bug-fixed**: Widen the div of the dev url next to the start/stop and add a tooltip that says “Copy dev url” and after copying it replace “Text copied successfully” with “Dev url copied successfully”
- **bug-fixed**: Regenerate button must show alert that says “Warning, regenerating the webhook url the previous url will no longer be available”.

# 1.32.0-rc1
- **added**: voice settings tab into settings section to configure provider, voice, tts model and stt model (only for voice chatbot)

# 1.31.4
- **bug-fixed**: bug fixed textarea
- **bug-fixed**: hide connector icon
- **bug-fixed**: set attributes and select block in panel button reply  

# 1.31.2-rc10
- **added**: Adds the ability to roll a chatbot back to a previous version

# 1.31.2-rc9
- **changed**: bug fix and change animation block intent selected on testit

# 1.31.2-rc8
- **changed**: change web log active 

# 1.31.2-rc7
- **changed**: change the web log animation of the selected intent

# 1.31.2-rc6
- **bug-fixed**: change attributes in web-request json body textarea to {{ attribute|json }}
- **bug-fixed**: fixed css textarea, bug "added attributes". 

# 1.31.2-rc5
- **added**: added webhook play and stop to header canvas

# 1.31.2-rc4
- **bug-fixed**: changed labels for add_kb_content action

# 1.31.2-rc3
- **added**: new action add_kb_content

# 1.31.2-rc2
- **bug-fixed**: changed freePlanLimitDate

# 1.31.3


# 1.31.2-rc1
- **bug-fixed**: test freePlanLimitDate


# 1.31.1
- **bug-fixed**: disabled widget log 


# 1.31.0


# 1.31.0-rc.14
- **bug-fixed**: deleted the connector object from the intent attributes connectors node when:
delete an intent (delete all incoming connectors)
delete an action (delete all outgoing connectors)
- **bug-fixed**: when rename an intent change the name of the block-contract-connector


# 1.31.0-rc.13
- **bug-fixed**: autodimension textarea onblur
- **bug-fixed**: click upload images on the whole div

# 1.31.0-rc.12
- **bug-fixed**: view voice icons
- **bug-fixed**: MqttClient subscription deleted on new widget message (MqttClient subscription only when open widget)
- **bug-fixed**: upload images
- **bug-fixed**: click upload images on the whole div
- **changed**: commented cds-changelog
- **changed**: increased minimum number of lines in json body


# 1.31.0-rc.11
- **bug-fixed**: update intent on change textarea
- **bug-fixed**: deleted log APP-COMP appconfig


# 1.31.0-rc.10
- **added**: action flow log


# 1.31.0-rc.9
- **bug-fixed**: bug fixed connect ws widget


# 1.31.0-rc.8
- **changed**: added auto scroll to bottom in logpanel


# 1.31.0-rc.7
- **added**: bug fixed chatlog webhook


# 1.31.0-rc.6
- **changed**: refactored textarea


# 1.31.0-rc.5
- **bug-fixed**: bug fixed select model Ai
- **changed**: web request changed json body from {{attribute}} to {{attribute | json}}


# 1.31.0-rc.4
- **added**: added lazy loading icons


# 1.31.0-rc.3
- **bug-fixed**: css center label in contract connector
- **changed**: chaged max_token in ai actions
- **changed**: open Advanced if they are valued in "Set attribute" action

# 1.31.0-rc.2
- **bug-fixed**: autocomplete panel dismissed when clicking on variables button
- **bug-fixed**: added models ollama


# 1.31.0-rc.1
- **added**: Ollama AI type and select custom models
- **canged**: select AI model with autocomplete


# 1.30.4
- **changed**: added LLM Ollama and changed template selection from select to input with autocomplete

# 1.30.3
- **bug-fixed**: css text-align and font-size in ng-select
- **bug-fixed**: added cds-select onReset in operand cds-action-assign-variable-v2

# 1.30.2
- **bug-fixed**: deleted log widget

# 1.30.1
- **bug-fixed**: fixed ExpressionChangedAfterItHasBeenCheckedError

# 1.30.0
- **changed**: Hide examples button if text exists in JSON buttons
- **bug-fixed**: Fixed graphic errors examples button in JSON buttons
- **bug-fixed**: Fixed logic example in JSON buttons
- **bug-fixed**: Fixed graphic errors in JSON buttons
- **added**: JSON buttons models
- **added**: more info JSON buttons
- **bug-fixed**: disabled JSON.parse in action jsonbuttons
- **added**: added json buttons
- **canged**: Hide examples button if text exists in JSON buttons
- **bug-fixed**: Fixed graphic errors examples button in JSON buttons 


# 1.29.2

# 1.29.1
- **added**: deepseek-chat llm model and claude 3.7
- **removed**: mixtral-8x7b-32768 model

# 1.29.2

# 1.29.1
- **added**: deepseek-chat llm model and claude 3.7
- **removed**: mixtral-8x7b-32768 model


# 1.30.0-rc.9
- **canged**: Hide examples button if text exists in JSON buttons

# 1.30.0-rc.8
- **bug-fixed**: Fixed graphic errors examples button in JSON buttons 
- **bug-fixed**: Fixed logic example in JSON buttons 
- **bug-fixed**: Fixed errors explode row in widget log
- **bug-fixed**: scroll to bottom in widget log

# 1.30.0-rc.7
- **bug-fixed**: Fixed graphic errors in JSON buttons 

# 1.30.0-rc.6
- **canged**: changed graphics of the log widget

# 1.30.0-rc.5
- **added**: JSON buttons models
- **added**: more info JSON buttons


# 1.30.0-rc.4
- **bug-fixed**: opacity label connector
- **bug-fixed**: show hide label connector
- **bug-fixed**: hide the label when the connector is not visible
- **bug-fixed**: remove the label when I remove a connector
- **bug-fixed**: hide contracted connector when delete or change connector from panel action
- **bug-fixed**: chack show-hide connectors on all actions
- **bug-fixed**: change z-index at connector menu
- **canged**: save the state of the contracted connector in the intent json


# 1.30.0-rc.3
- **bug-fixed**: disabled JSON.parse in action jsonbuttons


# 1.30.0-rc.2
- **changed**: Webhook remove chat actions (tagAction)
- **changed**: Webhook remove training and form sentences from blocks
- **bug-fixed**: when I create a copilot webhook passing in the body copilot:true
- **bug-fixed**: in the chatbot copilot webhook check the async loop

# 1.30.0-rc.1
- **added**: added json buttons
- **changed**: hide Button typing alias in action reply

# 1.30.0-rc.0
- **added**: hide/show single connector
- **bug-fixed**: web request 
- **changed**: change default intent color 

# 1.29.0-rc.15
- **bug-fixed**: new set thereIsWebResponse on createWebhook

# 1.29.0-rc.14
- **bug-fixed**: set thereIsWebResponse on createWebhook

# 1.29.0-rc.13
- **bug-fixed**: select default intent by subtype

# 1.29.0-rc.12
- **bug-fixed**: webhook css + services

# 1.29.0-rc.11
- **added**: new webhook

# 1.29.0-rc.3
- **changed**: web-response action UI improvements

# 1.29.0-rc.2
- **added**: web-response action

# 1.29.0-rc.1
- **added**: close intent as default internal intent for voice chatbot

# 1.28.3
- **bug-fixed**: widget into iframe not allows to use microphone

# 1.28.3-rc.1
- **bug-fixed**: widget into iframe not allows to use microphone

# 1.28.1
- **bug-fixed**: error in loadTokenMultiplier undefined value, called in CdsActionGPTTaskComponent
- **bug-fixed**: defaultfallback and start intents error to display in cds-panel-intent-list

# 1.28.1-rc.1
- **added**: create a new intent (float action menu) of the same color as the parent intent
- **bug-fixed**: fixed error in loadTokenMultiplier undefined value, called in CdsActionGPTTaskComponent
- **bug-fixed**: fix default fallback and start blocks error to display in cds-panel-intent-list

# 1.28.1
- **added**: doc for AI_PROMPT and WHATSAPP actions

# 1.28.0-rc.1
- **added**: added OpenIntentListState in local storage

# 1.28.0

# 1.28.0-rc.2
- **added**: added OpenIntentListState in local storage
- **added**: added widget log panel
- **changed**: new panel to change alpha color

# 1.28.0-rc.1
- **changed**: added sat-popover on change alpha color
- **bug-fixed**: element position start only the first time
- **bug-fixed**: cleanup of "stageService" file
- **bug-fixed**: on live test of chatbot or intent, save scale and position

# 1.27.0-rc.20
- **bug-fixed**: initStageSettings
- **bug-fixed**: set default alpha_connectors

# 1.27.0-rc.19
- **bug-fixed**: ai_prompt select image error

# 1.27.0-rc.18
- **bug-fixed**: on change scale and position in stage service

# 1.27.0-rc.17
- **bug-fixed**: connectors position on chatbot update/load/refresh

# 1.27.0-rc.16
- **bug-fixed**: answer in cds-action-ai-prompt

# 1.27.0-rc.15
- **bug-fixed**: RESERVED_INTENT_NAMES is undefined in cds-select component

# 1.27.0-rc.14
- **bug-fixed**: change the position value in localstorage when saving the zoom
- **bug-fixed**: close the color panel when I select a different intent or click a button in the options panel
- **bug-fixed**: connector alpha equal to generic connector alpha when create a new connector
- **bug-fixed**: show man icon in cds-panel-intent-list for "start" and "defaultfallback"
- **bug-fixed**: set connector alpha to 1 when mouse hover connector-out
- **bug-fixed**: Do not save or change the intent name when the name is "start" or "defaultfallback"
- **bug-fixed**: change z-index on the color panel by moving it below


# 1.27.0-rc.13
- **changed**: minor ui fix

# 1.27.0-rc.12
- **changed**: cds-action-ai UI improvements

# 1.27.0-rc.11
# 1.27.0-rc.10
- **bug-fixed**: fixed the starting position when changing scale when create a new connector
- **bug-fixed**: reset alpha color connectors when reload ds

# 1.27.0-rc.9
- **added**: cds-action-ai-prompt

# 1.27.0-rc.8
- **bug-fixed**: set "action menu" position inside stage
- **bug-fixed**: close "action panel" when pressing outside it
- **bug-fixed**: select only one intent or action at a time

# 1.27.0-rc.7
- **bug-fixed**: "start" position 

# 1.27.0-rc.6
- **changed**: customize intent "panel controls" by intent type
- **changed**: "cds-panel-intent-list" overlayed on stage

# 1.27.0-rc.5
- **changed**: set intent selected last level on the stage (always visible)
- **bug-fixed**: "start" and "defaulFallback" names duplicate in intent list 
- **added**: added maximus parameter to LocalStorage (stores the size of the action panel)

# 1.27.0-rc.4
- **changed**: set the default connector alpha to 0.7
- **changed**: open intent detail panel only when press more button 
- **bug-fixed**: "start" and "defaulFallback" names not allowed in block rename 

# 1.27.0-rc.3
- **bug-fixed**: set delayTime to 0 on the first text message of a reply 
- **bug-fixed**: change "Prompt" whit "User question" in cds-action-askgpt-v2 
- **bug-fixed**: slug in line in cds-action-replace-bot-v3 
- **bug-fixed**: text displayed in action gpt with up to 10 prompt lines
- **bug-fixed**: set the height of text boxes in button-panel to 5 lines

# 1.27.0-rc.2
- **bug-fixed**: change connector default color and alpha  

# 1.27.0-rc.1
- **added**: added panel to change intent and connector colors

# 1.26.0-rc.14
- **added**: management for free expired plan

# 1.26.0-rc.13
- **bug-fixed**: copy and paste intent/action from different chatbots; 
- **bug-fixed**: added vertical scroll to bot details page;

# 1.26.0-rc.12
- **added**: save the stage settings to local storage and load it at startup
- **bug-fixed**: set the position to the top of the intent when the element height is greater than the stage size; 

# 1.26.0-rc.11
- **bug-fixed**: hide connector on mouseover only if alphaConnectors is 0

# 1.26.0-rc.10
- **bug-fixed**: panel-intent-header error intent_display_name
- **added**: icon boy in panel-intent-detail
- **added**: button to show/hide connectors

# 1.26.0-rc.9
- **bug-fixed**: autocompleteOption is not showed in action-replace-bot-v3

# 1.26.0-rc.8
- **added**: autocompleteOptions on blockName into action-replace-bot-v3
- **changed**: autocompleteOptions in cds-text as array label-value

# 1.26.0-rc.7
- **changed**: botName with botId in action-replace-bot-v3

# 1.26.0-rc.6
- **added**: action-replace-bot-v3

# 1.26.0-rc.5
# 1.26.0-rc.4
# 1.26.0-rc.3
- **bug-fixed**: chatbot is not correctly selected in action-replace-bot-v2

# 1.26.0-rc.2
- **bug-fixed**: action-replace-bot-v2 not pass value correctly

# 1.26.0-rc.1
- **added**: slug as chatbot property and action-replace-bot-v2 option when user select a chatbot

# 1.25.0-rc.3
- **added**: intent and chatbot only agents visibility

# 1.25.0-rc.2
- **changed**: action-record translations and default values

# 1.25.1

# 1.25.0

# 1.25.0-rc.1
 **added**: lastRecordedUrl voiceFlow flow variable for action-record
 
# 1.24.0

# 1.24.0-rc.5
- **changed**: project-utils rules

# 1.24.0-rc.4
- **added**: info for default values in action replace-bot and action capture-user-reply
- **changed**: default avatar for chatbot

# 1.24.0-rc.3
- **bug-fixed**: minor fix

# 1.24.0-rc.2
- **added**: voice-twilio action category

# 1.24.0-rc.1
- **added**: add_tags action

# 1.23.0

# 1.23.0-rc.5
- **bug-fixed**: image is not saved in [WHATSAPP RECEIVER]
- **changed**: maxRow increased askgpt-v2 and gpt-task actions

# 1.23.0-rc.4
- **added**: success/else connectors in send-whatsapp action

# 1.23.0-rc.3
- **bug-fixed**: project_id is undefined in send-whatsapp action

# 1.23.0-rc.2
- **added**: send-whatsapp action

# 1.23.0-rc.1
- **bug-fixed**: managed right/left swipe to prevend back/next page load

# 1.22.1
# 1.22.0

# 1.22.0-rc.4
- **added**: uploaded control in audio base element

# 1.22.0-rc.3
- **bug-fixed**: minor fix action gpt-task on preview

# 1.22.0-rc.2
- **added**: fileUploadAccept env variable
- **added**: uploaded control after file is loaded

# 1.22.0-rc.1
- **added**: role guard to main root 

# 1.21.1
- **bug-fixed**: minor improvements

# 1.21.0

# 1.21.0-rc.16
- **added**: doc for new actions

# 1.21.0-rc.15
- **added**: image preload resolve for doc images
- **changed**: info-tooltip doc component UI

# 1.21.0-rc.14
-  **added**: changed: min value for max_tokens if citations checkbox is enabled

# 1.21.0-rc.13
-  **added**: 'connect_block', 'move_to_unassigned' and 'clear_transcript' actions
-  **added**: chatbot_id system-defined variable
-  **added**: enable 'connect_block' action only if present in project.profile

# 1.21.0-rc.12
-  **added**: formatType checkbox in action gpt-task
-  **added**: citations in action askkbv2
-  **added**: flowError variable in systemDefined array
-  **added**: community category 'Internal Processes'

# 1.20.6
- **removed**: export as csv option in cds-action-detail component

# 1.20.5
- **bug-fixed**: minor improvements

# 1.20.4

# 1.21.0-rc.11
- **bug-fixed**: minor improvements

# 1.21.0-rc.10
- **removed**: export as csv option in cds-action-detail component

# 1.21.0-rc.9
-  **added**: dynamicAttributes var description
-  **added**: response_type in action gpt task

# 1.21.0-rc.8
- **bug-fixed**: connector not updated while adding new command

# 1.21.0-rc.7
-  **added**: improvements on widget support component

# 1.20.3
- **bug-fixed**: minor improvements

# 1.20.2

# 1.21.0-rc.6
- **added**: timestamp, now, chatbotToken, UUID, UUIDv4 variables

# 1.21.0-rc.5
- **added**: o1-mini and o1-preview gpt models 

# 1.21.0-rc.4
-  **added**: inserted blockid and blockname parameters in the page url
- **bug-fixed**: graphical error when hovering over an empty intent when the "add action" button is displayed
- **bug-fixed**: get last child in url without parameters

# 1.21.0-rc.3
- **added**: 5m, 10m, 30m and 1h time slot for rules condition
- **bug-fixed**: copy "intent" without connectors
- **bug-fixed**: delete connector when "intent" is not selected
- **bug-fixed**: age-old bug of connector deletion error

# 1.21.0-rc.2
- **added**: removed all listener event when on navigation between tabs

# 1.21.0-rc.1
- **added**: loader while canvas is drawing intents and connectors

# 1.20.1

# 1.20.0

# 1.20.0-rc.1 
- **added**: slidet-top animation if autocomplete options is 
- **bug-fixed**: data.namespace is undefined ig attribute-dialog is opened from gpt actions
- **bug-fixed**: if autocomplete is open, cannot able to select variable from utils icon into cds-text component
- **bug-fixed**: if unknown namespace is selected and namaspaceAsName is deactiveted, reset to defautl namespace
- **bug-fixed**: if namespaceAsName is enabled and no namespace is selected, set the default one

# 1.19.4

# 1.19.4-rc.1
- **bug-fixed**: variable is not saved correctyle in cds-action-askkb-v2 

# 1.19.3

# 1.19.3-rc.5
- **added**: namespace variable added to attribute dialog if user request a preview in cds-action-askkb-v2

# 1.19.3-rc.4
- **added**: setAttributeBtn in cds-text base element component
- **added**: autocomplete options in white selecting namespace in cds-action-askkb-v2
- **bug-fixed**: cds-rules and cds-globals components do not scroll

# 1.19.3-rc.3
- **added**: ability to add wait time grather than 15s with text input in cds-action-wait
- **removed**: wait time grather than 15s in cds-action-reply and cds-action-reply-v2

# 1.19.3-rc.2
- **added**: delay-time grather than 10s with text input in cds-action-reply and cds-action-reply-v2
- **changed**: hide widget iframe when support component page is destroyed

# 1.19.3-rc.1
- **added**: checkbox use namespace as name in cds-action-ask-kbv2
- **changed**: dispose widget iframe when support component page is destroyed

# 1.19.1

# 1.19.1-rc.1
- **added**: limitCharsText to cds-action-reply-text v2
- **removed**: restartConversation from widget URL parameter

# 1.19.0

# 1.19.0-rc.2
- **added**: action doc contents 

# 1.19.0-rc.1
- **added**: tooltip element while hovering on menu action list

# 1.18.2-rc.3
- **added**: usage info into cds-action-gpt-task-v2 and cds-action-askkb-v2 actions
- **added**: variable to system-contenxt field into cds-action-gpt-task-v2 and cds-action-askkb-v2 actions
- **changed**: char limit to system-contenxt field into cds-action-gpt-task-v2 and cds-action-askkb-v2 actions

# 1.18.2

# 1.18.2-rc.2
- **changed**: disabled restartConversation in cds-panel-widget

# 1.18.2-rc.1
- **added**: convertToNumber function in cds-action-assign-variable

# 1.18.1

# 1.18.0-rc.5
- **added**: history property to cds-action-askkbv2

# 1.18.0-rc.4
- **added**: ani, dnis and callId voice property 
- **added**: disabled option to select base component

# 1.18.0-rc.3
- **added**: description msg for ignoreOperatingHours property into cds-action-online-agents

# 1.18.0-rc.2
- **added**: implement time slots on cds-action-operating-hours 
- **added**: ignoreOperatingHours property added on cds-action-online-agents-v2

# 1.18.0-rc.1
- **added**: cds-action-lead-update component
- **added**: gpt-4o-mini support

# 1.17.4
- **added**: gpt-4o-mini support 

# 1.17.3
- **bug-fixed**: if depId is not in list, set as null the assigned property

# 1.17.2
- **bug-fixed**: cds-action-askkb-v2 show same variable n-times into preview modal

# 1.17.1

# 1.17.1-rc.2
- **added**: check to hide/show actionCategory

# 1.17.1-rc.1
- **bug-fixed**: if two or more cds-action-reply-v2 is in the same intent, when user select one of them, also the first action is selected

# 1.17.0-rc.1
- **added**: check to project profile object to dynamically hide/show action

# 1.16.1

# 1.16.1-rc.1
- **bug-fixed**: connector not drowed if multiple cds-action-reply-v2 is in cascade 

# 1.16.0

# 1.16.0-rc.4
- **added**: eventActionChanged handler on cds-action-reply-v2

# 1.16.0-rc.3
- **added**: button alias

# 1.16.0-rc.2
- **added**: manage of blank answer for cds-action-askgpt-v2

# 1.16.0-rc.1
- **added**: connectors on cds-action-gallery buttons
- **changed**: disabled buttons click event 

# 1.15.0

# 1.15.0-rc.2
- **changed**: preview textarea min/max default line in cds-action-gpttask and cds-action-askgpt-v2
- **bug-fixed**: bot image profile is not loaded
 
# 1.15.0-rc.1
- **changed**: AI tokens default values for cds-action-gpt-task and cds-action-askkb-v2
- **changed**: timeout defautl values for voice actions

# 1.14.2
- **bug-fixed**: cds-action-delete-attribute not select the right value

# 1.14.1

# 1.14.0

# 1.14.0-rc.6
# 1.14.0-rc.5
- **added**: error message if token quotes exceeded

# 1.14.0-rc.4
- **bug-fixed**: add unexisting keys in action-askpgtv2

# 1.14.0-rc.3
# 1.14.0-rc.2
- **added**: voiceLanguage and voiceName variables to voiceFlow variables list

# 1.14.0-rc.1
- **added**: aiModels env variable managed for cds-action-askgpt and cds-action-gpt-task

# 1.13.1

# 1.13.0

# 1.13.0-rc.2
- **added**: new delay-text component to increment input timeout over 120s 
- **added**: ability to not activate NoInput and NoMatch connector if commands inside cds-action-replyv2 not contains buttons

# 1.13.0-rc.1
- **bug-fixed**: namespace select into cds-action-askgptv2 to not save data 

# 1.12.0 

# 1.12.0-rc.5
- **changed**: namescace model 
- **changed**: top_k range in action askkb_v2

# 1.12.0-rc.4
# 1.12.0-rc.3
- **added**: namespace, context and history properties into action-askgptv2

# 1.12.0-rc.2
- **removed**: disableInput option from voice actions

# 1.12.0-rc.1
- **changed**: voiceFlow variables restored
- **bug-fixed**: wait time in action-reply and action-reply-voice is incorrect if set to 0

# 1.11.0

# 1.11.0-rc.1
- **added**: cds-action-online-agents-v2

# 1.10.0

# 1.10.0-rc.3
# 1.10.0-rc.2
- **added**: status property to top left menu options to show/hide some options

# 1.10.0-rc.1
- **added**: 401 error code management on signInWithCustomToken

# 1.9.0

# 1.9.0-rc.2
- **added**: downloadURL in metadata obj while sending message from tiledesk

# 1.9.0-rc.1
- **added**: animation on 'Add action' cds-intent footer button
- **changed**: whatsappApiUrl to whatsappTemplatesBaseUrl env property

# 1.8.0

# 1.8.0-rc.2
- **changed**: set default values for cds-action-gpt-assistant and cds-action-reply-v2

# 1.8.0-rc.1
- **added**: cds-action-reply-v2
- **changed**: 'add action' button into cds-intent preview component UI changed

# 1.7.0

# 1.7.0-rc.1
- **added**: GPT-4o model into gpts actions
- **added**: dynamic label to delay-slider component
- **added**: voice flow variables
- **bug-fixed**: connector and timeout slider values not updated on changes

# 1.6.1

# 1.6.1-rc.1
- **changed**: encoded chatbot name in share link
- **bug-fixed**: assistantID is not saved correctly 

# 1.6.0

# 1.6.0-rc.6
- **added**: ai action category section <br> 
- **added**: clickout management for globals-detail panel <br>

# 1.6.0-rc.5
- **added**: ability to hide 'try on whatsapp' and 'test it out' header buttons if current route is not 'blocks'<br>
- **changed**: css of changelog component <br>

# 1.6.0-rc.4
- **added**: check on PRO action badge. show it depends on current project type and action plan availability<br>
- **bug-fixed**: if drop an action from an intent to another, connectors are lost<br>
 
# 1.6.0-rc.3
- **added**: form-data implementation as a body option in cds-action-web-request-v2<br>

# 1.6.0-rc.2
- **changed**: last_user_text user defined variable to lastUserText new user defined variable<br>
- **bug-fixed**: cds-action-gpt-assistant not save property as well<br>

# 1.6.0-rc.1
- **added**: cds-action-gpt-assistant<br>

# 1.5.2-rc.1
- **bug-fixed**: cds-action-set-attribute not save operand as well while select a variable from list<br>
- **bug-fixed**: cds-action-set-attribute tips select checkbox on click<br>
- **bug-fixed**: cds-action-reply textarea element autoresize on single row on focusout<br>

# 1.5.1

# 1.5.1-rc.1
- **bug-fixed**: cds-action-set-attribute-vs not show correct selected data if another action of the same type is already opened<br> 
- **bug-fixed**: cds-attributes save [object object] key while value text is changed<br> 

# 1.5.0

# 1.5.0-rc.3
- **added**: open variable-list component on keydown '{' in textarea component<br>
- **added**: previewAskPrompt function in openaiService<br>
 **added** namespace, max_tokens, temperature, top_k params in askkb action<br>
 **added** preview and ai settings in askkb action interface<br>
- **changed**:  gpttask action interface<br>
- **bug-fixed**: action-web-request-v2 not show correct selected data if another action of the same type is already opened<br>

# 1.5.0-rc.2
- **bug-fixed**: if chatbot not belongs to current project, redirect to unauthorized route<br> 

# 1.5.0-rc.1
- **added**: headers autocomplete options in web-request-v2 component<br>
- **added**: textarea component into action-gpt-task modal preview<br>
- **changed**: cds-popup position<br> 

# 1.4.0

# 1.3.2

# 1.4.0-rc.4
- minor improvements
- **bug-fixed**: community section doesn't scroll page<br>

# 1.4.0-rc.3
- **added**: autofocus on search input element on cds-add-action-menu floating panel component<br>
- **added**: ascendent ordering of actions in cds-add-action-menu floating panel<br>

# 1.4.0-rc.2
- **added**: cds-action-n8n<br>
- **added**: setTiledeskToken method on tiledesk-auth<br>

# 1.4.0-rc.1
- **added**: cds-action-speech-form voice action<br>
- **added**: cds-action-voice-play-prompt<br>
- **added**: audio-upload to manage audio file url and drag&drop action in cds-action-reply-audio<br>
- **changed**: open OptionMenu while adding a new unexisting option in cds-action-dtmf-menu voice component<br>
- **changed**: default value for request timeout in cds-action-web-requestv2<br>

# 1.3.1
- **bug-fixed**: document title fixed<br>

# 1.3.0
- **bug-fixed**: askgpt-v2 not create variables until detail is open<br>

# 1.3.0-rc.2
- **added**: lastUserDocumentAsAttachmentURL, lastUserDocumentAsInlineURL and strongAuthenticated variables<br>

# 1.3.0-rc.1
- **added**: settings section in cds-action-web-requestv2<br>
- **added**: decodedCustomJWT userDefined attribute var<br>

# 1.2.0

# 1.1.4

# 1.1.3

# 1.1.2

# 1.1.1

# 1.2.0-rc.10
- **added**: cds-action-brevo<br>
- **added**: default active tab on settings icon click<br>
- **removed**: import of cds/_variable.scss from components<br>

# 1.2.0-rc.9
- **added**: lazy modules<br>

# 1.2.0-rc.8
- **added**: PHONE_NUMBER to config-template env<br>

# 1.2.0-rc.7
- **added**: cds-action-dtmf-form and cds-action-blind-transfer<br>
- **added**: settings to vxml actions<br>
- **added**: gpt-4-preview type option to gpt-models<br>
- **bug-fixed**: action-replace-bot-v2 pass /+intentName<br>

# 1.2.0-rc.6
- **added**: brand name to header<br> 
- **bug-fixed**: if condition is changed in action-json-condition or filter, submit button is disabled<br>
- **bug-fixed**: if chatbot is associated with a dept and ther's depts with no chatbot associated with, do not show select with depts with no chatbot associated with<br>

# 1.2.0-rc.5
- **added**:  height on the iframe<br>
- **changed**: copy and paste, change action id when you paste<br>
- **changed**: change the cursor to + when the mouse is on the edge of the dot<br>
- **bug-fixed**: connectors disappear when you do action d&d.<br>

# 1.2.0-rc.4
- **bug-fixed**: minor bug-fixed<br>

# 1.2.0-rc.3
- **added**: DOCS translator object<br>

# 1.2.0-rc.2
- **added**: cds-action-customerio<br>
- **added**: customAttributes for support widget to identify current logged user plan<br>
- **removed**: assignResultTo from cds-action-customerio and cds-action-hubspot<br>

# 1.2.0-rc.1
- **added**: ability to copy/paste an action/block<br>

# 1.1.0

# 1.1.0-rc2
- **changed**: return changes to cds-attributes parent if attributes object is empty ( keys.length = 0 )<br>
- **bug-fixed**: cds-action-make and cds-action-hubspot bodyparameters set as object and not as a string<br>
- **bug-fixed**: cds-action-make and cds-action-hubspot custom-divider color<br>

# 1.1.0-rc1
- **added**: TYPE_GPT_MODEL const in utils and used in cds-action-askgptv2 and cds-action-gpt-task components<br>

# 1.0.14-rc.3
- **added**: dashboard integration redirect link in cds-action-qapla and cds-action-hubspot in favour of apiKey into action detail<br>
- **changed**: animation-delay reduced to 0 for all cds-panel components<br>
- **changed**: do not close and reopen again cds-panel-action-detail component if it's already opened<br>

# 1.0.14-rc.2
- **added**: new support component<br> 
- **added**: new play menu component<br>
- **added**: new share menu component<br>
- **added**: brandResources class now support nested array of objects<br>  

# 1.0.14-rc.1
- **added**: cds-action-askgptv2<br>
- **added**: variable-list tooltip description translations<br>
- **changed**: cds-action-code reduced max chars<br>  
- **changed**: cds-action-code available only for custom plan<br>

# 1.0.13.1
- **changed**: restore cds-action-change-department<br>

# 1.0.13

# 1.0.12

# 1.0.11.5
- **bug-fixed**: lowecase pipe not exist<br>

# 1.0.11.4
- **changed**: text limit to global value rows<br>

# 1.0.12-rc.3
- **added**: brandService added to load remote logos and resources<br>
- **changed**: logos and resources from remote json<br>
- **changed**: limit global value to 4026 characters<br>
- **bug-fixed**: lowecase pipe not exist<br>

# 1.0.12-rc.2
- **changed**: text limit to global value rows<br>

# 1.0.11.3
- **changed**: cds-action-delete-attribute now support all variables (userdefined and systemdefined)<br>

# 1.0.12-rc.1
- **added**: discord channel menu option on support bottom sidebar icon<br>
- **added**: style.scss, material-dashboard.scss and action-styl.scss as lazy load style<br>
- **changed**: show changelog only if minor version is changed<br> 
- **bug-fixed**: missing translations<br>
- **bug-fixed**: cds-textarea not updated<br>
- **bug-fixed**: widget installation code is not formatted while click on copy in Publish modal<br>
- **bug-fixed**: cannot read property of undefined reading _tdActionId with forms<br> 

# 1.0.11.2
- **bug-fixed**: cannot split of undefined<br>

# 1.0.11.1
- **bug-fixed**: cannot read property of undefined reading _tdActionId with forms<br>

# 1.0.11

# 1.0.11-rc.4
- **added**: cds-action-replace-bot-v2 with 'execute block' option<br>
- **added**: translation keys into cds-action components<br>
- **bug-fixed**: reset operator2 value if condition is 'IsEmpty' or 'isNull' or 'isUndefined'<br>
- **bug-fixed**: removed angular warning for readonly textarea deprecated propery with reactive Forms -> now ise control.disabled() or control.enabled()<br>
- **bug-fixed**: operand2 textarea not render textTag on init if readOnly is enabled<br>
- **bug-fixed**: if condition is changed to 'IsEmpty' or 'isNull' or 'isUndefined' in operand2 cds-action-json-condition textarea not reset correctly<br>
- **removed**: cds-action-replace-bot DEPRECATED<br>

# 1.0.11-rc.3
- **added**: isNull and isUndefined operator function for cds-action-json-condition<br>
- **bug-fixed**: compare alphabetic project/action plan rather than PLAN_NAME enum<br> 
- **bug-fixed**: attribute dialog-container component UI<br>
- **bug-fixed**: after deleted attribute from value field in cds-action-json-condition and cds-action-action-condition, restore base form with operator2.type = 'const'<br>
- **bug-fixed**: if click on existing condition and then add a new one, the last created condition is not pushed but replaced to che last selected condition<br>

# 1.0.11-rc.2
- **added**: share icon next to chatbot name in header component<br>
- **added**: badge on action-list for PRO action type<br>

# 1.0.11-rc.1
- **added**: cds-action-hubspot into integrations action-list section<br>
- **added**: check for action availability depends of current project plan<br>
- **bug-fixed**: on connect button with attributes (on undo, after deleting the intent, the intent connectors are not created)<br>

# 1.0.10

# 1.0.10-rc.4
- **added**: error message if global key contains not allowed chaacters<br>

# 1.0.10-rc.3
- **added**: ability to set variable as global key<br>
- **changed**: text limit to code textarea cds-action-code<br>
- **changed**: text limit to prompt textarea cds-action-gpt-task<br>

# 1.0.10-rc.2
- **added**: limit to 4 line for cds-action-code preview input box<br>
- **changed**: removed variable and emoji options from global value input detail component<br>

# 1.0.10-rc.1
- **added**: JSON.stringify function in TYPE_FUNCTION_LIST for cds-action-set-attribute<br>

# 1.0.9

# 1.0.9-rc.1
- **added**: cds-action-code<br>
- **added**: cds-mat-tooltip on variable-list item to show current variable description<br>
- **added**: currentPhoneNumber leadInfo attributes variable<br>
- **bug-fixed**: if open cds-panel-action-detail, then the stage is not draggable with mouse connected<br>

# 1.0.8

# 1.0.8-rc.1
- **added**: cds-global-panel-detail component to add/update/delete an existing global variable<br>
- **bug-fixed**: cannot set iframe url into cds-action-reply<br>
- **bug-fixed**: cannot delete image because of path url error<br>

# 1.0.7

# 1.0.7-rc.11
- **added**: trueIntent and falseIntent property into cds-action-make<br>
- **added**: cds-splash-screen component inside cds-globals section if no global variables are set to current chatbot<br>
- **changed**: activate submit button and disable 'Value' textarea i operator is equal to 'isEmpty' in cds-action-json-condition <br>
- **bug-fixed**: form and question icons not updated realtime if form or question is set<br>
- **bug-fixed**: cds-intent not draggable in some top point of the component<br>

# 1.0.7-rc.10
- **added**: success/failure branch on cds-action-gpt-task<br>
- **added**: GitHub link on sidebar bottom menu<br>
- **added**: ability to use local svg icon for menu component<br>
- **changed**: set 'Content-type' header option as 'application/json'<br> automatically if user select 'body' radio option, remove 'Content-type' header option  if user select 'none' in radio button<br>
- **changed**: moved globals on bottom in variable-list component<br>

# 1.0.7-rc.9
- **added**: upload/link option while loading an image from a source file or a link ora a variable dynamically<br>
- **added**: leadAttributes section for variableList<br>
- **added**: support icon menu on bottom section in cds-sidebar<br>
- **added**: cds-changelog component for new updates news<br>
- **added**: show function select if operand.function has a value in cds-action-assign-variable-v2<br>
- **added**: dynamic reuse of cds-menu element<br>
- **changed**: color defined variables<br> 
- **added**: cds-textarea in button url section to add variable as url for a button reply element<br>
- **bug-fixed**: floating action list hide called intent --> new Xpositioning<br> 

# 1.0.7-rc.8
- **added**: fullfillment section to cds-settings-developer tab section<br>
- **bug-fixed**: connectorTo not found (connector-point is fill but connector is not created )<br>
- **removed**: unused variable colors;<br>

# 1.0.7-rc.7
- **added**: label over a connector<br>
- **bug-fixed**: cds-globals not updated<br>
- **bug-fixed**: cds-action-make url is rendered ad variable into cds-textarea component<br>

# 1.0.7-rc.6
- **added**: cds-action-make<br>
- **added**: JSONparse function into cds-action-assing-variable-v2<br>
- **added**: padding to scaleAndCenter bottom-right button icon<br>
- **bug-fixed**: cds-action-assign-variable-v2 operand create double value obj<br>
- **bug-fixed**: cds-attributes not save changes in input component<br>
- **bug-fixed**: do not permit special chars when adding new variable<br>

# 1.0.7-rc.5
- **added**: cds-action-assign-variable-v2<br>

# 1.0.7-rc.4
- **added**: cdkDragPreview UI while dragging an action into the same block<br>
- **added**: cds-globals component to manage global attributes variables into chatbot obj<br>
- **added**: global variables to variablesList utils obj<br>
- **bug-fixed**: patch in action reply buttons without UUIDV4<br>
- **bug-fixed**: if clear operand variable inside cds-action-assign-variable, operation obj is not updated<br>
- **bug-fixed**: if 'readonly' input variable is updated in parent cds-textarea component, tag badge is not created <br>
# 1.0.7-rc.3
- **added**: close behaviour on mouse-tips modal close header icon<br>
- **bug-fixed**: close the add-actions-menu by clicking Backspace<br>
- **bug-fixed**: added an action from the floating menu<br>
- **bug-fixed**: changed the field type in the form email field<br>
- **bug-fixed**: cannot be able to restart the same intent while testing it on widget page<br>

# 1.0.7-rc.2
- **added**: mouse/trackpad tips<br>
- **added**: ability to add action from floating 'add action' button on each block<br>
- **changed**: cds-connector color on start and isLast intent elements<br>
- **changed**: aligned component to new Regex for variables with {{<\var>}}<br>
- **changed**: cds-action-assign-variable enable possibility to add custom text on operand2 property<br>
- **changed**: cds-intent footer 'Add action' button UI<br>
- **changed**: new services for updating an intent with multimple operations <br>
- **bug-fixed**: variable-list userDefined expansion panel not opened from the <br>second time

# 1.0.7-rc.1
- **added**: redirect to unauthorized page if signInWithCustomtoken response with 401 error<br>
- **bug-fixed**: cannot delete chatbot profile image<br>
- **bug-fixed**: action-web-requestv2 headers attributes variable not saved with double curly brackets<br>
- **bug-fixed**: cannot delete first button into cds-action-reply elements<br>
- **bug-fixed**: cannot clear header attriibutes on cds-web-request-v2<br>

# 1.0.6

# 1.0.6-rc.1
- **added**: Export/import redirect function on header menu option<br>
- **added**: extension panel on variable list<br>
- **added**: baseHref into angular.json<br>
- **added**: imageRepoService abstract service to recover chatbot profile image<br>
- **bug-fixed**: set default value for activeDetailSection<br>

# 1.0.5

# 1.0.5-rc.3
- **bug-fixed**: unable to restart widget flow if panel is already opened once (you had to click twice to restart the flow: first time to open panel and the second to restart the flow )<br>

# 1.0.5-rc.2
- **added**: cds-action-condition(w/out else branch)<br>
- **bug-fixed**: cds-reply button element not<br>
- **bug-fixed**: unable to delete bot avatar image profile<br>

# 1.0.4

# 1.0.4-rc.1
- **added**: network offline modal<br>
- **added**: menu component on left header tiledesk hover icon click<br>
- **bug-fixed**: goToKNB dashboard link <br>

# 1.0.3
- **added**: menu component on left header tiledesk hover icon click<br>
- **bug-fixed**: attribute.nextActionIntent not updated after change intent obj<br>
- **bug-fixed**: intent name not updated on intent-list component<br>
- **bug-fixed**: goToKNB dashboard link <br>

# 1.0.2

# 1.0.2-rc.1
 minor improvements

# 1.0.1

# 1.0.1-rc.1
- **added**: cds-action-qapla<br>
- **changed**: select and button in department choise in chatbot detail section<br>
- **bug-fixed**: modal-window not show translated labels<br>
- **bug-fixed**: question/form button in cds-intent canvas element not updated in realtime<br>
- **bug-fixed**: form-add-field height not fixed and change cds-dashboard main height<br>
- **bug-fixed**: connectors not adapted on cds-intent height changes<br>
- **bug-fixed**: afterviewinit stage is traslated and hides 'start' intent<br>
- **bug-fixed**: if only default department exist and not has a bot, do not show choise department section <br>
- **removed**: possibility to add a new action on the selected intent from bottom section of the same intent<br>

# 1.0.0

# 0.0.8
- **added**: retrocompatibility with intent that already contains an action of type 'connect block'<br>
- **changed**: routing path /cds/ to /chatbot/<br>
- **changed**: base href into intex.html<br>

# 0.0.7
- **added**: translations on action_category panel-element<br>
- **added**: disabled text highlight on zoom-in/zoom-out icon double click event<br>
- **added**: limit scale zoom<br>
- **changed**: intent base padding<br>
- **changed**: hide secrets section<br>
- **changed**: restored version on logo mouse hover <br>
- **changed**: preview label on cds-action-gpt-task component<br>
- **changed**: increased minRow cds-action-hide-message<br>
- **changed**: preview label in favour of icon in cds-action-close and cds-action-agent-handoff<br>
- **changed**: cds-settings detail section button UI<br>
- **bug-fixed**: cds-action-reply-gallery preview not open button on click<br>
- **bug-fixed**: cds-panel-button-configuration not save url changes<br>
- **bug-fixed**: start intent show 'add action' button on hover<br>
- **bug-fixed**: cannot drag action from an existing block to a new one<br>
- **bug-fixed**: cds-panel-action-detail not change action data on action change<br>

# 0.0.6
- **added**: translations<br>
- **added**: brandService<br>
- **added**: remove connect to block from Capture user reply<br>
- **changed**: thicken the connectors by one px<br>
- **changed**: gray connector color<br>

# 0.0.5
- **added**: loader on cds-dashboard<br>
- **added**: cds-secrets component in cds-sidebar (beta)<br>
- **bug-fixed**: buttons connector not aligned with button-container while dragging<br>

# 0.0.4
- **added**: new cds-modal-activate-bot while publishing a chatbot<br>
- **added**: options on cds-connector<br>
- **added**: drag icon in cds-description component only for previewMode<br>
- **changed**: background and icon colors in cds-sidebar and cds-panel-intents-list<br>
- **changed**: cds-action padding increased <br>
- **changed**: cds-action-reply text element background and padding increased<br>
- **removed**: webhook option from panel-intent-controls component<br>

# 0.0.3
- **added**: cds-option zoom-in zoom-out and centerStage<br>
- **added**: type in metadata element in cds-action-reply components<br>
- **bug-fixed**: live-active-intent animation restored<br>

# 0.0.2
- **added**: hashing routing strategy<br>
- **added**: check before add new userDefined variable<br>
- **added**: ability to delete a userDefined variable<br>
- **added**: 404 not found component<br>
- **changed**: minor UI improvements<br>
- **bug-fixed**: not sent null text if textarea is null in action-reply image and gallery elements<br>


# 0.0.1
 first deploy<br>