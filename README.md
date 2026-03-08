# Data-structure-partical-program-21
# Graph Representation using Adjacency List

graph = {}

n = int(raw_input("Enter number of vertices: "))

for i in range(n):
    graph[i] = []

e = int(raw_input("Enter number of edges: "))

for i in range(e):
    u = int(raw_input("Enter starting vertex: "))
    v = int(raw_input("Enter ending vertex: "))
    graph[u].append(v)
    graph[v].append(u)

print("Adjacency List:")
for key in graph:
    print key, "->", graph[key]
