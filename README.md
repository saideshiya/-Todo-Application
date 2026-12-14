# Ex03 To-Do List using JavaScript
## Date:

## AIM
To create a To-do Application with all features using JavaScript.

## ALGORITHM
### STEP 1
Build the HTML structure (index.html).

### STEP 2
Style the App (style.css).

### STEP 3
Plan the features the To-Do App should have.

### STEP 4
Create a To-do application using Javascript.

### STEP 5
Add functionalities.

### STEP 6
Test the App.

### STEP 7
Open the HTML file in a browser to check layout and functionality.

### STEP 8
Fix styling issues and refine content placement.

### STEP 9
Deploy the website.

### STEP 10
Upload to GitHub Pages for free hosting.

## PROGRAM
```

import com.sun.net.httpserver.*;
import java.net.*;
import java.io.*;
import java.util.*;

public class TodoApp {

    static ArrayList<String> tasks = new ArrayList<>(
        Arrays.asList("Drink Water", "Complete module",
                      "Submit Assignment", "Buy Fruits"));
    static ArrayList<Boolean> completed = new ArrayList<>(
        Arrays.asList(false, false, false, false));

    public static void main(String[] args) throws Exception {

        HttpServer server = HttpServer.create(
            new InetSocketAddress(8080), 0);

        server.createContext("/", exchange -> {

            if (exchange.getRequestMethod().equals("POST")) {

                String data = new String(
                    exchange.getRequestBody().readAllBytes(), "UTF-8");

                Map<String, String> form = new HashMap<>();

                for (String s : data.split("&")) {
                    String[] p = s.split("=", 2);
                    form.put(URLDecoder.decode(p[0], "UTF-8"),
                        p.length > 1 ? URLDecoder.decode(p[1], "UTF-8") : "");
                }

                if (form.containsKey("add")) {
                    String task = form.getOrDefault("task", "").trim();
                    if (!task.isEmpty()) {
                        tasks.add(task);
                        completed.add(false);
                    }
                }

                if (form.containsKey("done")) {
                    int i = Integer.parseInt(form.get("done"));
                    if (i >= 0 && i < tasks.size())
                        completed.set(i, true);
                }

                if (form.containsKey("delete")) {
                    int i = Integer.parseInt(form.get("delete"));
                    if (i >= 0 && i < tasks.size()) {
                        tasks.remove(i);
                        completed.remove(i);
                    }
                }

                exchange.getResponseHeaders().set("Location", "/");
                exchange.sendResponseHeaders(303, -1);
                exchange.close();
                return;
            }

            StringBuilder html = new StringBuilder("""
            <!DOCTYPE html>
            <html>
            <head>
            <title>TaskFlow</title>
            <meta name="viewport" content="width=device-width, initial-scale=1">
            <style>
            * {
                margin: 0;
                padding: 0;
                box-sizing: border-box;
            }

            body {
                min-height: 100vh;
                display: flex;
                justify-content: center;
                align-items: center;
                font-family: Arial, sans-serif;
                background:
                    radial-gradient(circle at 5% 5%, #5145c5, transparent 25%),
                    radial-gradient(circle at 95% 95%, #087da0, transparent 25%),
                    #101326;
                color: white;
                padding: 20px;
            }

            .container {
                width: 100%;
                max-width: 330px;
                padding: 25px 22px;
                background: rgba(255,255,255,0.10);
                border: 1px solid rgba(255,255,255,0.13);
                border-radius: 20px;
                box-shadow: 0 15px 40px #0005;
            }

            h1 {
                text-align: center;
                font-size: 27px;
                margin-bottom: 10px;
            }

            .subtitle {
                text-align: center;
                color: #c4c4d5;
                font-size: 13px;
                margin-bottom: 25px;
            }

            .add-form {
                display: flex;
                gap: 9px;
                margin-bottom: 18px;
            }

            input {
                width: 100%;
                min-width: 0;
                padding: 12px;
                border: none;
                border-radius: 9px;
                background: #41445b;
                color: white;
                outline: none;
            }

            input::placeholder {
                color: #ccccd5;
            }

            button {
                border: none;
                color: white;
                cursor: pointer;
                border-radius: 9px;
                font-weight: bold;
            }

            .add-btn {
                background: #7551f5;
                padding: 12px 15px;
                white-space: nowrap;
            }

            .task-list {
                display: flex;
                flex-direction: column;
                gap: 10px;
            }

            .task {
                display: flex;
                align-items: center;
                justify-content: space-between;
                gap: 8px;
                background: #41445b;
                padding: 13px;
                border-radius: 11px;
            }

            .task span {
                flex: 1;
                min-width: 0;
                overflow-wrap: anywhere;
                font-size: 13px;
            }

            .task.done span {
                text-decoration: line-through;
                color: #aaa;
            }

            .actions {
                display: flex;
                gap: 7px;
            }

            .done-btn, .delete-btn {
                width: 29px;
                height: 29px;
                font-size: 14px;
            }

            .done-btn {
                background: #00c96b;
            }

            .delete-btn {
                background: #ff3458;
            }

            button:hover {
                opacity: 0.8;
            }

            @media(max-width: 380px) {
                .container {
                    padding: 20px 15px;
                }
                .add-btn {
                    padding: 10px;
                }
            }
            </style>
            </head>

            <body>
            <div class="container">
                <h1>TaskFlow</h1>
                <p class="subtitle">Organize your day beautifully.</p>

                <form class="add-form" method="post">
                    <input type="text" name="task"
                    placeholder="Add a new task..." required>
                    <button class="add-btn" name="add">Add Task</button>
                </form>

                <div class="task-list">
            """);

            for (int i = 0; i < tasks.size(); i++) {

                html.append("<div class='task ")
                    .append(completed.get(i) ? "done" : "")
                    .append("'><span>")
                    .append(escape(tasks.get(i)))
                    .append("</span><div class='actions'>");

                if (!completed.get(i)) {
                    html.append("<form method='post'>")
                        .append("<button class='done-btn' name='done' value='")
                        .append(i).append("'>✓</button></form>");
                }

                html.append("<form method='post'>")
                    .append("<button class='delete-btn' name='delete' value='")
                    .append(i).append("'>▮</button></form>")
                    .append("</div></div>");
            }

            html.append("""
                </div>
            </div>
            </body>
            </html>
            """);

            byte[] response = html.toString().getBytes("UTF-8");

            exchange.getResponseHeaders().set(
                "Content-Type", "text/html; charset=UTF-8");

            exchange.sendResponseHeaders(200, response.length);
            exchange.getResponseBody().write(response);
            exchange.close();
        });

        server.start();
        System.out.println("TaskFlow running at http://localhost:8080");
    }

    static String escape(String s) {
        return s.replace("&", "&amp;")
                .replace("<", "&lt;")
                .replace(">", "&gt;")
                .replace("\"", "&quot;")
                .replace("'", "&#39;");
    }
}
```


## OUTPUT
<img width="1362" height="632" alt="image" src="https://github.com/user-attachments/assets/cfd82863-b1dc-483a-afbe-833ddd2e165a" />



## RESULT
The program for creating To-do list using JavaScript is executed successfully.
