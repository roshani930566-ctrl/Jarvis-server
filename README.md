# Jarvis-server
Jarvis assistant online server
from flask import Flask, request, jsonify

app = Flask(__name__)

@app.route("/")
def home():
    return "JARVIS AI Server is Online!"

@app.route("/chat", methods=["POST"])
def chat():
    data = request.get_json()
    message = data.get("message", "")
    return jsonify({
        "reply": "Hello! Main JARVIS hoon. Aapne kaha: " + message
    })

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=10000)
