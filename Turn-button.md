# Turn button

![The turn button in its four states](screenshots/turn-button.png)

The turn button sits after the Actions buttons and changes with the combat on the scene you are viewing:

| It reads | When | A click |
| :--- | :--- | :--- |
| **Rest** | Out of combat, or while the GM is still preparing a combat | Opens the system's rest dialogue |
| **Rest** (dimmed) | A combat is running without this token | Nothing: the tooltip says why |
| **Initiative** | The token is in a running combat and has no initiative yet | Rolls initiative |
| **End turn** | It is the token's turn | Ends the turn (in each action phase) |
| **Waiting** | Someone else's turn, or while the initiative dice settle | Nothing |

- **Chips:** once rolled, your initiative shows as a chip. On **End turn**, a second chip shows the action points left in this phase (muted at 0); its tooltip gives the round's points, then the phase's. With the Simplified phases rule, it shows the round's points less those used.
- **Your turn starting** makes the button pulse three times. With reduced motion turned on in your system, it shows a steady ring for the whole turn instead.
- **RMU's optional rule** rolls initiative for everyone at the start of each round, so the button only asks for initiative when your combatant has none.
- **A player's End turn** is passed to the GM, so it needs the GM logged in.
- **A combat not linked to a scene** shows on every scene, so **Rest** may be dimmed on a scene without the fight. Link the combat to its scene in the combat tracker to avoid it.
- If the combat moves on between drawing the button and your click, the HUD warns you instead of acting on a stale turn.
- **Collapse** hides the turn button too, even in combat.
