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

1. **Style Normalization**
   A Style‑Normalization Network (e.g., Pix2Pix U‑Net or a conditional GAN) takes the colorful, complex graffiti input and “cleans” it into a simplified, plain‑font text image. It’s trained with a combination of reconstruction loss (to match ground‑truth plain text) and adversarial loss (to encourage realism).

2. **Text Mask Generation**
   A Semantic Segmentation Decoder processes the normalized image and outputs either:

   * **Binary mask**: one channel indicating “text vs. background,” or
   * **Per‑character mask**: multiple channels, one per character class.
     This module is trained with cross‑entropy (for multi‑class) or Dice loss (for mask overlap), highlighting exactly where each letter appears.

3. **CRNN‑CTC Recognition**
   The segmented (masked) image is fed into the same CRNN‑CTC network described earlier:

   * **CNN** extracts stroke and contour feature maps
   * **Map‑to‑Sequence** squeezes those maps into a time‑step sequence
   * **BiLSTM** layers capture context in both directions
   * **Linear + CTC Loss** predicts character‑plus‑blank logits
   * **CTC Decoding** (greedy or beam search) yields the final text string.

> This three‑stage approach first normalizes style, then pinpoints letter regions, and finally performs end‑to‑end OCR on the cleaned, segmented image.

## Multitask Image→Image + OCR
1. **Shared Feature Encoding**
   A single CNN backbone (e.g., ResNet or the encoder portion of a U‑Net) processes the input graffiti image and extracts high‑level feature maps that capture both style and shape information.

2. **Multi‑Task Decoding**
   The shared features are fed into three parallel heads:

   * **Style‑Normalization Decoder**
     Cleans up the graffiti into a plain‑font text image, using the same reconstruction + adversarial training as before.
   * **Segmentation Decoder**
     (e.g., a U‑Net or DeepLab mask head) Produces a pixel‑precise letter mask—either binary or per‑character—trained with cross‑entropy or Dice loss to highlight each glyph’s boundary.
   * **Style Classification Head**
     A fully connected layer + softmax that assigns the graffiti to style categories (e.g., wildstyle, bubble letters, stencil).

3. **Fused Text Image Creation**
   The outputs of the Style‑Normalization and Segmentation decoders are combined into a single “normalized text image” with crisp, clean letters isolated against a blank background.

4. **End‑to‑End OCR with CRNN‑CTC**
   This fused image is then passed through the CRNN‑CTC network described earlier:

   * **CNN** for stroke and contour features
   * **Map‑to‑Sequence** to convert spatial maps into a temporal sequence
   * **BiLSTM** layers for bidirectional context
   * **Linear + CTC Loss** for character‑plus‑blank logits
   * **CTC Decoding** (greedy or beam search) to produce the final text transcription

By sharing a single encoder and branching into three specialized decoders, this multitask approach simultaneously normalizes style, segments letters, classifies graffiti style, and then reads the text end‑to‑end.

> This approach is based on the work presented during the 31st ACM International Conference on Multimedia by Ying Yang et al. entitled "A Multitask Framework for Graffiti-to-Image Translation". You can access their paper [here](https://doi.org/10.1145/3581783.3612589).