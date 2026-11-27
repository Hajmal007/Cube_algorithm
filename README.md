# Cube_algorithm
Contains all the 3x3 Rubik's cube algorithm for OLL, PLL, F2L
#include <arpa/inet.h>
#include <netinet/in.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/socket.h>
#include <unistd.h>

#define PORT 8080
#define BUFFER_SIZE 4096

static const char *HTML_PAGE =
    "<!DOCTYPE html>"
    "<html lang=\"en\">"
    "<head>"
    "  <meta charset=\"UTF-8\" />"
    "  <meta name=\"viewport\" content=\"width=device-width, initial-scale=1.0\" />"
    "  <title>3x3 Rubik's Cube Formulas (F2L, OLL, PLL)</title>"
    "  <style>"
    "    body { font-family: Arial, sans-serif; max-width: 820px; margin: 40px auto; padding: 0 16px; background: #f5f7fa; color: #1f2937; }"
    "    h1 { margin-bottom: 8px; }"
    "    .tabs { display: flex; gap: 10px; margin: 20px 0; }"
    "    button { padding: 10px 18px; border: none; border-radius: 6px; cursor: pointer; font-weight: bold; background: #e5e7eb; color: #111827; }"
    "    button.active { background: #2563eb; color: #ffffff; }"
    "    .card { background: #ffffff; border-radius: 8px; padding: 14px 18px; margin-bottom: 12px; box-shadow: 0 1px 3px rgba(0,0,0,0.08); }"
    "    .case-name { font-weight: bold; color: #111827; margin-bottom: 4px; }"
    "    .alg { font-family: monospace; font-size: 1.05rem; color: #0f766e; }"
    "  </style>"
    "</head>"
    "<body>"
    "  <h1>3x3 Rubik's Cube Formula Reference</h1>"
    "  <p>Select a category to filter algorithms.</p>"
    "  <div class=\"tabs\">"
    "    <button id=\"btn-ALL\" class=\"active\" onclick=\"renderCategory('ALL')\">All</button>"
    "    <button id=\"btn-F2L\" onclick=\"renderCategory('F2L')\">F2L</button>"
    "    <button id=\"btn-OLL\" onclick=\"renderCategory('OLL')\">OLL</button>"
    "    <button id=\"btn-PLL\" onclick=\"renderCategory('PLL')\">PLL</button>"
    "  </div>"
    "  <div id=\"formulas\"></div>"
    "  <script>"
    "    const formulas = ["
    "      { category: 'F2L', name: 'Basic Right Insert (F2L #1)', alg: \"U R U' R'\" },"
    "      { category: 'F2L', name: 'Basic Left Insert (F2L #2)', alg: \"U' L' U L\" },"
    "      { category: 'F2L', name: 'Split Pair & Insert', alg: \"R U R' U' R U R'\" },"
    "      { category: 'OLL', name: 'Sune (OLL 27)', alg: \"R U R' U R U2 R'\" },"
    "      { category: 'OLL', name: 'Anti-Sune (OLL 26)', alg: \"L' U' L U' L' U2 L\" },"
    "      { category: 'OLL', name: 'H / Cross Case (OLL 28)', alg: \"(R U R' U') (R U' R' U2) (R U' R')\" },"
    "      { category: 'PLL', name: 'Ua Perm (Edges Cycle)', alg: \"M2 U M U2 M' U M2\" },"
    "      { category: 'PLL', name: 'T Perm (Corners + Edges)', alg: \"R U R' U' R' F R2 U' R' U' R U R' F'\" },"
    "      { category: 'PLL', name: 'Y Perm (Diagonal Corners)', alg: \"F R U' R' U' R U R' F' (R U R' U') (R' F R F')\" }"
    "    ];"
    "    function renderCategory(cat) {"
    "      ['ALL', 'F2L', 'OLL', 'PLL'].forEach(c => {"
    "        document.getElementById('btn-' + c).classList.toggle('active', c === cat);"
    "      });"
    "      const container = document.getElementById('formulas');"
    "      const filtered = cat === 'ALL' ? formulas : formulas.filter(f => f.category === cat);"
    "      container.innerHTML = filtered.map(f => `"
    "        <div class=\"card\">"
    "          <div class=\"case-name\">[${f.category}] ${f.name}</div>"
    "          <div class=\"alg\">${f.alg}</div>"
    "        </div>"
    "      `).join('');"
    "    }"
    "    renderCategory('ALL');"
    "  </script>"
    "</body>"
    "</html>";

int main(void) {
    int server_fd, client_fd;
    struct sockaddr_in address;
    int opt = 1;
    socklen_t addrlen = sizeof(address);
    char buffer[BUFFER_SIZE] = {0};

    server_fd = socket(AF_INET, SOCK_STREAM, 0);
    if (server_fd < 0) {
        perror("socket failed");
        exit(EXIT_FAILURE);
    }

    setsockopt(server_fd, SOL_SOCKET, SO_REUSEADDR, &opt, sizeof(opt));

    address.sin_family = AF_INET;
    address.sin_addr.s_addr = INADDR_ANY;
    address.sin_port = htons(PORT);

    if (bind(server_fd, (struct sockaddr *)&address, sizeof(address)) < 0) {
        perror("bind failed");
        close(server_fd);
        exit(EXIT_FAILURE);
    }

    if (listen(server_fd, 10) < 0) {
        perror("listen failed");
        close(server_fd);
        exit(EXIT_FAILURE);
    }

    printf("Server running at http://localhost:%d\n", PORT);

    while (1) {
        client_fd = accept(server_fd, (struct sockaddr *)&address, &addrlen);
        if (client_fd < 0) {
            perror("accept failed");
            continue;
        }

        read(client_fd, buffer, BUFFER_SIZE - 1);

        char response[16384];
        int content_length = (int)strlen(HTML_PAGE);
        snprintf(
            response,
            sizeof(response),
            "HTTP/1.1 200 OK\r\n"
            "Content-Type: text/html; charset=UTF-8\r\n"
            "Content-Length: %d\r\n"
            "Connection: close\r\n\r\n"
            "%s",
            content_length,
            HTML_PAGE
        );

        write(client_fd, response, strlen(response));
        close(client_fd);
        memset(buffer, 0, sizeof(buffer));
    }

    close(server_fd);
    return 0;
}

