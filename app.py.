from flask import Flask, request, jsonify
import joblib
import os

app = Flask(_name_)

# Memuat model Machine Learning
MODEL_PATH = os.path.join(
    os.path.dirname(_file_),
    "antihoax_model (2).joblib"
)

model = joblib.load(MODEL_PATH)


@app.route("/", methods=["GET"])
def home():
    return jsonify({
        "status": "success",
        "message": "API AntiHoax AI aktif"
    })

@app.route("/health", methods=["GET"])
def health():
    return jsonify({
        "status": "healthy",
        "model": "loaded"
    })


@app.route("/predict", methods=["POST"])
def predict():
    data = request.get_json(silent=True) or {}

    berita = data.get("text", "")

    if not isinstance(berita, str) or not berita.strip():
        return jsonify({
            "error": "Teks berita tidak boleh kosong"
        }), 400

        hasil = model.predict([berita])[0]

    return jsonify({
        "berita": berita,
        "hasil_deteksi": str(hasil)
    })


if _name_ == "_main_":
    port = int(os.environ.get("PORT", 10000))
    app.run(host="0.0.0.0", port=port)
