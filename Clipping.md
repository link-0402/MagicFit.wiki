# Clipping

**Clipping** marks the places on the body where its skin shows through the clothing you're working on. The marks update while you work, with every tool, Blender's own included.

![The Clipping sub-tab](images/body-fit/clipping.png)

1. Open **Body Fit → Clipping** and pick the **Body**.
2. Turn on the checkbox in the **Clipping** panel's header.
3. Select the clothing, or edit, paint or sculpt it. The marks show on the body.

Skin that only shows between the mesh's vertices is looked for once you pause. The panel says "measuring..." until that's done.

| The panel says | Meaning |
| --- | --- |
| skin shows in 3 places | Skin comes through in that many spots. **Up to** is how deep the mesh lies under the skin there. |
| 2 places out of sight | The same, but nobody can see it as the model stands now: between touching thighs, in a cleft or under other clothing. Marked faintly. |
| 40 vertices inside the body | Vertices of the mesh that are inside, seen or not. |
| 12 within the margin | Outside the body, but closer than **Margin**. |
| no skin shows | Something is inside, but none of it can be seen. |
| clear | Nothing is inside, and no skin comes through. |

| Setting | Default | What it does |
| --- | --- | --- |
| **Color** | pink | Color and opacity of the marks. |
| **Margin** | 0 | Also marks clothing that is outside the body but closer than this, more faintly. |
| **In Front** | off | Shows the marks through everything, such as outer layers. |

- **Fix what it shows** with [Body Fit](Body-Fit), or with better [weights](Weight-Transfer) if it only clips in a pose.
- **Check poses too:** places out of sight can come out when the legs part.

## If it doesn't work

- **"Edit or select a mesh to check it"** → select the clothing. The body itself doesn't count.
- **"Turn on Show Overlays to check"** → turn on the viewport's overlays (top right).
- **No marks while posing** → in Object Mode, click the clothing, **Shift**-click the armature, then enter Pose Mode. The clothing has to stay selected.
- **Clipping hidden under outer layers** → turn on **In Front**.
