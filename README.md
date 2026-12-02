# Explosiovania Route Mapper

Plan and visualize Explosiovania speedrun routes on an interactive map. Draw routes across regions, find abilities, health and soul upgrades, keys, save points, and exits, and share your routes as JSON.

## Open the mapper

Download [Explosiovania_Route_Mapper.html](Explosiovania_Route_Mapper.html) and open it in your browser. The mapper runs offline as a single HTML file. There is no installation or build step.

## Plan a route

1. Choose a region and select **New route**, or use the starter route.
2. Press **R** or choose **Route**, then click the map to add waypoints. Use **Undo point** to remove the last waypoint from the selected line.
3. Scroll to zoom. Hold **Ctrl** while dragging, or drag with the right mouse button, to pan. Use **Fit map** to reset the view.
4. Set the line width, color mode, and direction arrows in the route panel. New routes use **Progressive gradient**. You can apply the gradient to each zone or across the entire route.

Choose **New line** to draw a separate pass when you revisit a region. Each revisit starts with its own gradient, which you can customize with the color controls. Use **Line in this region** to switch between passes. **Clear region** clears the main line for that region. **Remove line** removes the selected revisit line.

Blue diamonds mark health and soul upgrade locations. Most upgrade positions are estimates from the source data.

## Add notes and edit the map

- Press **T** or choose **Text**, then click the map to add a note. You can also double-click the map to add a note or double-click an existing note to edit it.
- Press **V** or choose **Select**. Click or drag a waypoint, a direction arrow, or a note. Selecting an arrow selects the waypoint it points toward. Drag empty space to select multiple items. **Ctrl/⌘+click** toggles an item, and **Shift** adds to the selection.
- In Select mode, **Ctrl/⌘+A** selects the current line's waypoints and the current region's notes. **Delete** or **Backspace** removes selected items. **Esc** clears the selection.
- **Ctrl/⌘+Z** undoes an edit. **Ctrl/⌘+Shift+Z** or **Ctrl/⌘+Y** redoes it. Notes are included in autosave and exported JSON.

## Save and share routes

Route edits save automatically in your current browser when local storage is available. Reloading the same page restores your routes, selected route, and region. Use **Export JSON** to back up or share your routes, and **Import JSON** to open a route file in another browser. You can also edit the route JSON in the sidebar and select **Apply JSON**.

The upstream software license is included in [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt).

## Credits and Licensing

Explosiovania Route Mapper is an unofficial, fan-made speedrun planning and route visualization tool.

Map data and portions of the map transformation logic are derived from [Explosiovania Map Viewer by NeroDev7](https://github.com/NeroDev7/Explosiovania-Map-Viewer), whose software is licensed under the MIT License.

Explosiovania and its original map data belong to their respective copyright holders.

This project is not affiliated with or endorsed by the developers of Explosiovania.
