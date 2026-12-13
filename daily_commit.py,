import datetime
import json
import os
import pathlib
import random
import urllib.request

NOW = datetime.datetime.now(datetime.timezone.utc)
TODAY = NOW.date()
FOLDER = "machine-learning-notes"

TOPICS = [
    "gradient descent and how learning rate affects convergence",
    "bias vs variance trade-off",
    "overfitting, underfitting and regularization (L1 vs L2)",
    "how backpropagation computes gradients",
    "the attention mechanism in transformers",
    "tokenization: BPE vs WordPiece vs SentencePiece",
    "cross-entropy loss and why it is used for classification",
    "precision, recall, F1 and when accuracy misleads",
    "train/validation/test splits and data leakage",
    "decision trees, random forests and gradient boosting",
    "k-means clustering and choosing k",
    "PCA and dimensionality reduction",
    "batch normalization vs layer normalization",
    "dropout and why it reduces overfitting",
    "convolutional neural networks and receptive fields",
    "RNNs, LSTMs and the vanishing gradient problem",
    "embeddings and cosine similarity",
    "prompt compression and how LLMLingua-2 drops tokens",
    "fine-tuning vs LoRA vs prompt tuning",
    "reinforcement learning basics: policy, reward, value function",
    "Adam optimizer vs SGD with momentum",
    "cross-validation and hyperparameter search",
]

FALLBACK = (
    "Revisited this topic today. Key idea to remember: write down the "
    "assumption the method makes first, then check when it breaks."
)


def plan():
    rng = random.Random(TODAY.isoformat())
    count = 0 if rng.random() < 0.12 else rng.randint(2, 9)
    return sorted(rng.sample(range(24), count))


def ask_gemini(topic):
    key = os.environ.get("GEMINI_API_KEY")
    if not key:
        return FALLBACK
    model = os.environ.get("GEMINI_MODEL", "gemini-2.5-flash")
    url = (
        "https://generativelanguage.googleapis.com/v1beta/models/"
        + model + ":generateContent?key=" + key
    )
    prompt = (
        "Write a concise machine learning study note (90-140 words, plain "
        "markdown, no title) for a CS student about: " + topic + ". "
        "Include one concrete example or common mistake and end with one "
        "question to self-test."
    )
    body = json.dumps({"contents": [{"parts": [{"text": prompt}]}]}).encode()
    req = urllib.request.Request(
        url, body, {"Content-Type": "application/json"}
    )
    try:
        with urllib.request.urlopen(req, timeout=30) as r:
            data = json.load(r)
        return data["candidates"][0]["content"]["parts"][0]["text"].strip()
    except Exception as exc:
        print("Gemini failed:", exc)
        return FALLBACK


def main():
    hours = plan()
    print("Plan for", TODAY, hours)
    if NOW.hour not in hours and os.environ.get("FORCE") != "true":
        print("Not a scheduled hour; nothing to do.")
        return

    rng = random.Random(str(TODAY) + "-" + str(NOW.hour))
    topic = rng.choice(TOPICS)
    note = ask_gemini(topic)

    path = pathlib.Path(FOLDER) / TODAY.strftime("%Y-%m") / (TODAY.strftime("%d") + ".md")
    path.parent.mkdir(parents=True, exist_ok=True)
    with path.open("a", encoding="utf-8") as f:
        f.write("\n## " + NOW.strftime("%H:%M") + " UTC - " + topic + "\n\n" + note + "\n")

    verbs = ["add", "expand", "clarify", "revise", "log"]
    pathlib.Path("/tmp/msg.txt").write_text(
        "ml-notes: " + rng.choice(verbs) + " " + topic[:60] + "\n"
    )


if __name__ == "__main__":
    main()
