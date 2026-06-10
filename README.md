# 🎵 AI Music Generation using LSTM (MIDI Music Generator)

## 📌 Project Overview

This project is an AI-based music generation system that learns musical patterns from MIDI files and generates new compositions using a deep learning model. The model is built using an LSTM (Long Short-Term Memory) neural network trained on symbolic music data.

The goal is to demonstrate how recurrent neural networks can learn sequential patterns in music and generate original melodies that resemble human-composed music.

---

## 🚀 Features

* Loads and processes MIDI music datasets
* Extracts musical notes and chords using `music21`
* Converts music into numerical sequences for training
* Builds an LSTM-based neural network using TensorFlow/Keras
* Trains the model to predict the next musical note
* Uses temperature sampling for creative music generation
* Converts generated sequences back into MIDI files
* Saves trained models and generated music for reuse

---

## 🧠 Tech Stack

* Python 🐍
* TensorFlow / Keras
* music21
* NumPy
* Google Colab (GPU training)
* Google Drive (storage)

---

## 📂 Project Structure

```
MusicAI/
│
├── dataset/               # MIDI dataset (520+ files)
├── data/
│   └── notes.pkl         # Extracted note sequences
│
├── models/
│   ├── best_model.keras  # Best trained model (checkpoint)
│   └── final_model.keras # Final saved model
│
├── generated/
│   ├── song1.mid
│   ├── song2.mid
│   └── song3.mid
│
└── Music_Generator.ipynb # Main Colab notebook
```

---

## ⚙️ How It Works

### 1. Data Collection

A dataset of 500+ MIDI files was collected containing classical piano compositions.

### 2. Data Preprocessing

* MIDI files were parsed using `music21`
* Notes and chords were extracted
* Converted into integer sequences
* Created input-output training pairs using sliding windows

### 3. Model Architecture

The model is a sequential LSTM network:

* Embedding Layer → Converts notes into dense vectors
* LSTM Layer 1 → Learns short-term patterns
* Dropout → Prevents overfitting
* LSTM Layer 2 → Learns long-term dependencies
* Dense Layers → Output probability distribution over notes

### 4. Training

* Loss Function: Categorical Crossentropy
* Optimizer: Adam
* Trained using GPU on Google Colab
* Best model saved using ModelCheckpoint

### 5. Music Generation

* Seed sequence is selected randomly
* Model predicts next note iteratively
* Temperature sampling adds creativity
* Output converted back into MIDI format

---

## 🎼 Results

The trained model is capable of generating:

* Coherent musical phrases
* Recognizable melodies
* Non-repetitive sequences (using temperature sampling)

While not perfect, the model successfully learns musical structure from raw MIDI data.

---

## 📈 Training Performance

* Vocabulary size: ~348 unique notes/chords
* Dataset size: ~520 MIDI files
* Training epochs: 30
* Final validation accuracy: ~37–40%
* Loss consistently decreased during training

---

## 🎧 Sample Output

Generated music files are stored in:

```
generated/
```

You can play `.mid` files using:

* VLC Media Player
* GarageBand
* Online MIDI players

---

## ⚠️ Challenges Faced

* Handling inconsistent MIDI file formats
* Instrument detection warnings from `music21`
* Preventing repetitive note generation
* Balancing creativity vs. musical structure

---

## 🔮 Future Improvements

* Use Transformer-based architecture instead of LSTM
* Train on larger multi-instrument datasets
* Add rhythm and velocity modeling
* Improve generation diversity using beam search
* Convert MIDI output directly to audio (WAV/MP3)

---

## 📌 How to Run

1. Open the notebook in Google Colab
2. Mount Google Drive
3. Load dataset from Drive
4. Run preprocessing cells
5. Train or load saved model
6. Generate music
7. Save MIDI outputs

---

## 👨‍💻 Author

**Lyson Reysam Mbughi**

Computer Network Engineering Student
University of Malawi (UNIMA)

GitHub: https://github.com/Reysam50

Portfolio: https://lyson-reysam-mbughi-portifolio-webs.vercel.app

LinkedIn: www.linkedin.com/in/lyson-mbughi-455743353

---

## 📄 License

This project is for educational purposes.
