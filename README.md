# Explosiovania Route Mapper

Plan and visualize Explosiovania speedrun routes on an interactive map. Draw routes across regions, find abilities, red keys, and exits, and share your routes as JSON.

## Open the mapper

Download [Explosiovania_Route_Mapper.html](Explosiovania_Route_Mapper.html) and open it in your browser. The mapper runs offline as a single HTML file. There is no installation or build step.

## Plan a route

1. Choose a region and select **New route**, or use the starter route.
2. Click the map to add waypoints. Use **Ctrl+Z** or **Undo point** to remove the last waypoint from the selected line.
3. Scroll to zoom. Hold **Ctrl** while dragging, or drag with the right mouse button, to pan. Use **Fit map** to reset the view.
4. Set the line width, color mode, and direction arrows in the route panel. New routes use **Progressive gradient**. You can apply the gradient to each zone or across the entire route.

Choose **New line** to draw a separate pass when you revisit a region. Each revisit starts with its own gradient, which you can customize with the color controls. Use **Line in this region** to switch between passes. **Clear region** clears the main line for that region. **Remove line** removes the selected revisit line.

## Save and share routes

Route edits save automatically in your current browser when local storage is available. Reloading the same page restores your routes, selected route, and region. Use **Export JSON** to back up or share your routes, and **Import JSON** to open a route file in another browser. You can also edit the route JSON in the sidebar and select **Apply JSON**.

The upstream software license is included in [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt).

## Credits and Licensing

Explosiovania Route Mapper is an unofficial, fan-made speedrun planning and route visualization tool.

Map data and portions of the map transformation logic are derived from [Explosiovania Map Viewer by NeroDev7](https://github.com/NeroDev7/Explosiovania-Map-Viewer), whose software is licensed under the MIT License.

Explosiovania and its original map data belong to their respective copyright holders.

This project is not affiliated with or endorsed by the developers of Explosiovania.
