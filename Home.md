# Motivation
Whenever I stroll through Melbourne’s labyrinthine laneways, I find myself drawn to the riot of paint scrawled across its walls. Street art courses through the city’s veins, a living testament to its creativity and heritage. From the grand frescoes of Drewery Alley to the ever‑evolving murals in Hosier Lane, every corner bursts with color. Yet much of this work remains tantalizingly cryptic—intricate “tags,” the artists’ personal signatures or emblems, deliberately woven into ornate calligraphy. These coded marks, like fingerprints, proclaim their creators’ presence while guarding their meaning. Occasionally, one discovers fleeting phrases or single words ensconced in elaborate flourishes—intentionally or otherwise, they defy easy reading. My aim, through this project, is to unlock those hidden layers: to invite viewers beyond the surface spectacle and into the rich narratives that pulse beneath Melbourne’s graffiti canvas.

# Past Work
In 2017, researchers at Purdue University—supported by the U.S. Department of Homeland Security—introduced a prototype mobile app designed to translate gang graffiti for first responders. Dubbed the Gang Graffiti Automatic Recognition and Interpretation system (GARI), it relied on a central database to store images of graffiti along with metadata such as location and timestamp. GARI applied early image‑analysis techniques—color recognition, image segmentation, and classification—to generate approximate translations of graffiti messages.

Despite its promise, GARI was ultimately shelved when persistent inaccuracies rendered it unreliable for law‑enforcement use. Those shortcomings stemmed largely from the limitations of the image‑analysis tools available at the time. Today, however, significant advances in machine learning have reopened the door to more accurate interpretation. This project seeks to revive the concept in a lightweight, user‑friendly form—empowering graffiti enthusiasts and curious bystanders alike to decode the stories hidden behind the spray‑painted walls of their city.

# Approaches 

## End‑to‑end Image→Text using CRNN-CTC Network

## Image→Image Normalization + OCR

## Multitask Image→Image + OCR
This approach is based on the work presented during the 31st ACM International Conference on Multimedia by Ying Yang et al. entitled "A Multitask Framework for Graffiti-to-Image Translation". You can access their paper [here](https://doi.org/10.1145/3581783.3612589).