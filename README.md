# SDE

#include <iostream>
#include <vector>
#include <queue>
#include <algorithm>  
#include <map>
#include <set>
#include <climits>
#include <numeric>
using namespace std;

class Graph {
private:
    map<int, vector<pair<int, int>>> adj;

    struct DSU {
        vector<int> parent, rank;

        DSU(int n) {
            parent.resize(n);
            rank.resize(n, 0);
            iota(parent.begin(), parent.end(), 0);
        }

        int find(int x) {
            if (parent[x] != x)
                parent[x] = find(parent[x]);
            return parent[x];
        }

        bool unite(int a, int b) {
            a = find(a);
            b = find(b);

            if (a == b) return false;

            if (rank[a] < rank[b])
                swap(a, b);

            parent[b] = a;

            if (rank[a] == rank[b])
                rank[a]++;

            return true;
        }
    };

public:
    void addVertex(int v) {
        adj[v];
        cout << "Vertex added: " << v << endl;
    }

    void addEdge(int u, int v, int w) {
        if (!adj.count(u) || !adj.count(v)) {
            cout << "Invalid vertex!\n";
            return;
        }

        if (w < 0) {
            cout << "Negative weights not allowed!\n";
            return;
        }

        for (auto &p : adj[u]) {
            if (p.first == v) {
                p.second = w;
                for (auto &q : adj[v])
                    if (q.first == u)
                        q.second = w;
                cout << "Edge updated!\n";
                return;
            }
        }

        adj[u].push_back({v, w});
        adj[v].push_back({u, w});

        cout << "Edge added!\n";
    }

    void removeEdge(int u, int v) {
        if (!adj.count(u) || !adj.count(v)) {
            cout << "Invalid vertices!\n";
            return;
        }

        auto eraseNeighbour = [](auto &list, int x) {
            list.erase(
                remove_if(list.begin(), list.end(),
                    [x](auto p) {
                        return p.first == x;
                    }),
                list.end()
            );
        };

        eraseNeighbour(adj[u], v);
        eraseNeighbour(adj[v], u);

        cout << "Edge removed!\n";
    }

    void removeVertex(int v) {
        if (!adj.count(v)) {
            cout << "Vertex not found!\n";
            return;
        }

        for (auto &p : adj)
            remove_if(p.second.begin(), p.second.end(),
                [v](auto x) {
                    return x.first == v;
                });

        for (auto &p : adj) {
            auto &list = p.second;
            list.erase(
                remove_if(list.begin(), list.end(),
                    [v](auto x) {
                        return x.first == v;
                    }),
                list.end()
            );
        }

        adj.erase(v);
        cout << "Vertex removed!\n";
    }

    void display() {
        cout << "\nGraph Representation:\n";

        for (auto &p : adj) {
            cout << p.first << " -> ";

            for (auto &x : p.second)
                cout << "(" << x.first
                     << ", " << x.second << ") ";

            cout << endl;
        }
    }

    void shortestPath(int src, int dest) {
        if (!adj.count(src) || !adj.count(dest)) {
            cout << "Invalid vertices!\n";
            return;
        }

        map<int, long long> dist;
        map<int, int> parent;

        for (auto &p : adj)
            dist[p.first] = LLONG_MAX;

        priority_queue<
            pair<long long, int>,
            vector<pair<long long, int>>,
            greater<pair<long long, int>>
        > pq;

        dist[src] = 0;
        pq.push({0, src});

        while (!pq.empty()) {
            auto [d, u] = pq.top();
            pq.pop();

            if (d != dist[u])
                continue;

            for (auto &edge : adj[u]) {
                int v = edge.first;
                int w = edge.second;

                if (d + w < dist[v]) {
                    dist[v] = d + w;
                    parent[v] = u;
                    pq.push({dist[v], v});
                }
            }
        }

        if (dist[dest] == LLONG_MAX) {
            cout << "No path exists!\n";
            return;
        }

        cout << "Shortest distance: "
             << dist[dest] << endl;

        vector<int> path;

        for (int v = dest;; v = parent[v]) {
            path.push_back(v);
            if (v == src) break;
        }

        reverse(path.begin(), path.end());

        cout << "Path: ";

        for (int v : path)
            cout << v << " ";

        cout << endl;
    }

    bool cycleDFS(int u, int parent,
                  set<int> &visited) {
        visited.insert(u);

        for (auto &edge : adj[u]) {
            int v = edge.first;

            if (!visited.count(v)) {
                if (cycleDFS(v, u, visited))
                    return true;
            }
            else if (v != parent) {
                return true;
            }
        }

        return false;
    }

    void detectCycle() {
        set<int> visited;

        for (auto &p : adj) {
            if (!visited.count(p.first)) {
                if (cycleDFS(p.first, -1, visited)) {
                    cout << "Cycle detected!\n";
                    return;
                }
            }
        }

        cout << "No cycle detected!\n";
    }

    void connectedComponents() {
        set<int> visited;
        int count = 0;

        for (auto &p : adj) {
            int start = p.first;

            if (visited.count(start))
                continue;

            count++;

            queue<int> q;
            q.push(start);
            visited.insert(start);

            cout << "Component " << count << ": ";

            while (!q.empty()) {
                int u = q.front();
                q.pop();

                cout << u << " ";

                for (auto &edge : adj[u]) {
                    int v = edge.first;

                    if (!visited.count(v)) {
                        visited.insert(v);
                        q.push(v);
                    }
                }
            }

            cout << endl;
        }

        cout << "Total components: " << count << endl;
    }

    void kruskal() {
        vector<tuple<int, int, int>> edges;
        map<int, int> index;
        int i = 0;

        for (auto &p : adj)
            index[p.first] = i++;

        for (auto &p : adj) {
            for (auto &e : p.second) {
                if (p.first < e.first)
                    edges.push_back({
                        e.second, p.first, e.first
                    });
            }
        }

        sort(edges.begin(), edges.end());

        DSU dsu(adj.size());

        long long total = 0;
        int selected = 0;

        cout << "Minimum Spanning Tree:\n";

        for (auto &e : edges) {
            int w, u, v;
            tie(w, u, v) = e;

            if (dsu.unite(index[u], index[v])) {
                cout << u << " - " << v
                     << " : " << w << endl;

                total += w;
                selected++;
            }
        }

        if (selected != (int)adj.size() - 1) {
            cout << "Graph is disconnected; "
                 << "no spanning tree exists.\n";
        }

        cout << "Total MST weight: "
             << total << endl;
    }

    void degree(int v) {
        if (!adj.count(v)) {
            cout << "Vertex not found!\n";
            return;
        }

        cout << "Degree of vertex "
             << v << " = "
             << adj[v].size() << endl;
    }
};

int main() {
    Graph g;
    int choice;

    do {
        cout << "\n===== GRAPH NETWORK SYSTEM =====\n";
        cout << "1. Add Vertex\n";
        cout << "2. Add Edge\n";
        cout << "3. Remove Edge\n";
        cout << "4. Remove Vertex\n";
        cout << "5. Display Graph\n";
        cout << "6. Shortest Path\n";
        cout << "7. Detect Cycle\n";
        cout << "8. Connected Components\n";
        cout << "9. Minimum Spanning Tree\n";
        cout << "10. Find Degree\n";
        cout << "0. Exit\n";

        cout << "Enter choice: ";
        cin >> choice;

        int u, v, w;

        switch (choice) {
        case 1:
            cout << "Enter vertex: ";
            cin >> v;
            g.addVertex(v);
            break;

        case 2:
            cout << "Enter u, v, weight: ";
            cin >> u >> v >> w;
            g.addEdge(u, v, w);
            break;

        case 3:
            cout << "Enter vertices: ";
            cin >> u >> v;
            g.removeEdge(u, v);
            break;

        case 4:
            cout << "Enter vertex: ";
            cin >> v;
            g.removeVertex(v);
            break;

        case 5:
            g.display();
            break;

        case 6:
            cout << "Enter source and destination: ";
            cin >> u >> v;
            g.shortestPath(u, v);
            break;

        case 7:
            g.detectCycle();
            break;

        case 8:
            g.connectedComponents();
            break;

        case 9:
            g.kruskal();
            break;

        case 10:
            cout << "Enter vertex: ";
            cin >> v;
            g.degree(v);
            break;

        case 0:
            cout << "Program terminated.\n";
            break;

        default:
            cout << "Invalid choice!\n";
        }

    } while (choice != 0);

    return 0;
}
