# algorithm-assignment
🏎️ Savior of the Louvre — A Dynamic Dijkstra’s Simulation

This project simulates a real-time police chase through the streets of Paris, modeled as a directed weighted graph.
Two cars — Car A (burglars) and Car B (police) — race across the city as traffic conditions, roadblocks, and one-way restrictions change dynamically.

🚗 Key Features

Graph-based city map: Loaded from a JSON file (graph_with_metadata.json), where nodes are intersections and edges are roads with weights representing travel time.

Custom Dijkstra’s Algorithm: Implemented from scratch (no imports) to find the shortest path in real-time.

Dynamic environment: Random events (traffic jams, blockages, and one-way restrictions) alter the graph temporarily and trigger path recalculations.

Two-car simulation:

Car A (Burglars) starts from node 0 and aims to reach an exit node (e.g., node 48).

Car B (Police) starts after a 3-step delay from node 49, chasing Car A with a 1.5× speed advantage.

Adaptive pathfinding: Both cars recalculate optimal routes in response to changing road conditions.

Catch and win conditions: Simulation ends when:

Car A reaches the exit → “Burglars vanish like thin air…”

Car B catches Car A → “Paris Police! Saviour of the Louvre!”

🧩 Output

Logs every timestep (simulation.json) with:

Car positions, progress, Dijkstra paths

Dynamic events (traffic, blockages, one-way changes)

Catch or escape status

💡 Optional Visualization

View the chase in real-time using matplotlib or networkx.draw() — highlighting car movements, exit nodes, and event-affected edges.

A thrilling mix of graph algorithms, real-time simulation, and dynamic path replanning — inspired by the art heist chase through Paris!
