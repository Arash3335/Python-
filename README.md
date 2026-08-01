from flask import Flask

app = Flask(__name__)

@app.route("/")
def home():
    return """
    <h1>سلام</h1>
    <p>سرور Flask با موفقیت اجرا شد.</p>
    """

@app.route("/pay")
def pay():
    return "اینجا محل اتصال به API رسمی زرین‌پال است."

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000, debug=True)zarinpal_project/
│
├── app.py
├── config.py
├── database.py
├── payment.py
├── verify.py
├── templates/
│   ├── index.html
│   ├── success.html
│   └── failed.html
├── static/
├── requirements.txt
└── transactions.dbpip install flask requestsFlask
requestspython app.pyzarinpal_project/
│
├── app.py
├── config.py
├── database.py
├── payment.py
├── verify.py
├── templates/
│   ├── index.html
│   ├── success.html
│   └── failed.html
├── static/
├── requirements.txt
└── transactions.db
