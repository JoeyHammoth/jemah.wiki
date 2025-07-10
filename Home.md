# Motivation
Whenever I stroll through Melbourne’s labyrinthine laneways, I find myself drawn to the riot of paint scrawled across its walls. Street art courses through the city’s veins, a living testament to its creativity and heritage. From the grand frescoes of Drewery Alley to the ever‑evolving murals in Hosier Lane, every corner bursts with color. Yet much of this work remains tantalizingly cryptic—intricate “tags,” the artists’ personal signatures or emblems, deliberately woven into ornate calligraphy. These coded marks, like fingerprints, proclaim their creators’ presence while guarding their meaning. Occasionally, one discovers fleeting phrases or single words ensconced in elaborate flourishes—intentionally or otherwise, they defy easy reading. My aim, through this project, is to unlock those hidden layers: to invite viewers beyond the surface spectacle and into the rich narratives that pulse beneath Melbourne’s graffiti canvas.

# Past Work
In 2017, researchers at Purdue University—supported by the U.S. Department of Homeland Security—introduced a prototype mobile app designed to translate gang graffiti for first responders. Dubbed the Gang Graffiti Automatic Recognition and Interpretation system (GARI), it relied on a central database to store images of graffiti along with metadata such as location and timestamp. GARI applied early image‑analysis techniques—color recognition, image segmentation, and classification—to generate approximate translations of graffiti messages. They published a paper outlining these techniques which could be found [here](https://doi.org/10.1117/1.JEI.26.5.051409).

Despite its promise, GARI was ultimately shelved when persistent inaccuracies rendered it unreliable for law‑enforcement use. Those shortcomings stemmed largely from the limitations of the image‑analysis tools available at the time. Today, however, significant advances in machine learning have reopened the door to more accurate interpretation. This project seeks to revive the concept in a lightweight, user‑friendly form—empowering graffiti enthusiasts and curious bystanders alike to decode the stories hidden behind the spray‑painted walls of their city.

# Approaches 

## End‑to‑end Image→Text using CRNN-CTC Network

1. **Convolutional Feature Extraction**
   The input image passes through a stack of `Conv2D` + `ReLU` + `MaxPool` layers. This CNN block learns to accentuate strokes, textures, and contours, producing a set of spatial feature maps.

2. **Map‑to‑Sequence Conversion**
   We “squeeze” the feature maps along their height dimension, collapsing each vertical column into a single feature vector. That gives us a sequence of length **W** (the width of the original feature map), shaped as `(time-steps, batch, feature-dim)`.

3. **Bidirectional Sequence Modeling**
   Two layers of **BiLSTM** process this sequence. By reading both left‑to‑right and right‑to‑left, the network captures contextual information across the entire graffiti line.

4. **Character Prediction with CTC**
   A fully connected layer projects each LSTM output to logits over the alphabet plus a “blank” token. We train with **Connectionist Temporal Classification (CTC)** loss, which aligns the variable‑length network outputs to the ground‑truth text without needing individual character bounding boxes.

5. **Decoding**
   At inference time, we apply either **greedy** or **beam‑search** CTC decoding to convert the network’s logits into the most likely character sequence.

> This end‑to‑end architecture learns to read unsegmented graffiti directly from pixels to text.

## Image→Image Normalization + OCR

## Multitask Image→Image + OCR
This approach is based on the work presented during the 31st ACM International Conference on Multimedia by Ying Yang et al. entitled "A Multitask Framework for Graffiti-to-Image Translation". You can access their paper [here](https://doi.org/10.1145/3581783.3612589).