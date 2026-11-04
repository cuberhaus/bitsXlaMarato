# bitsXlaMarato

By: Pol Casacuberta, Tatiana Meyer, Pablo Vega, Ton Vilà Devpost:
<https://devpost.com/software/aneurism-detection-with-markrcnn>

## Demo

[![Aorta Viewer demo video](brag-output/brag.jpg)](brag-output/brag.mp4)

Click the image to play the 21-second video. The two diameters shown come from
one real frame at the app's default pixel scale. They illustrate the original
and improved measurement methods and are not a diagnosis.

Music: Sascha Ende, [ende.app](https://ende.app/en) (CC BY 4.0).

## Inspiration

We were very inclined to work in this project because we thought we could solve
the problem presented with our knowledge. Also, we were very excited to put
ourselves into learning some new technologies and experiencing a Hackathon.

## What it does

This program converts an ecography into several frames to then detect the
abdominal aorta. When it is located, we generate a 3D model and determine if the
patient suffers from an aneurism by automatically calculating the diameter of
the maximum point of the aorta. All of this is ready to be used by a GUI we
built. The detected aorta can be seen in a red color and a 3D model is
generated, which can be rotated as desired. Also, a video is generated with the
marked aorta.

## How we built it

We fine-tuned Mask RCNN with some hand-made markups of some of the patients.
This resulted in a trained model that we then applied to detect the aorta in
other patients. We then programmed a script to generate a 3D model of the aorta
found in the pictures so we could see more clearly the aneurism in case it was
present.

## Challenges we ran into

Firstly, using a AI its always a bit challenging, but in this case we could make
it work. Also, time is a very big factor of every Hackathon, but in this case we
consider we were very efficient as a group.

## Accomplishments that we're proud of

We are proud of finishing on time and delivering a product that the challengers
will find useful to further investigate into AAA.

## What we learned

A lot of Python and how to use a AI. Before we did not know a lot about marking
images and we were a bit worried it would not work after investing so much time
into it.

## Setup

### Prerequisites

- Python 3.10+
- Node.js 18+
- Git LFS (model weights are stored with LFS)

### Quick Start

```bash
# Pull model weights (required on first clone)
git lfs pull

# Install dependencies and launch both servers
make dev
```

This starts the FastAPI backend on `:8001` and the Angular frontend on `:4200`.
Open <http://localhost:4200> to use the web interface.

### Available Commands

| Command                     | Description                                             |
| --------------------------- | ------------------------------------------------------- |
| `make dev`                  | Install deps + launch backend and frontend              |
| `make dev-backend`          | Start FastAPI backend only                              |
| `make dev-frontend`         | Start Angular dev server only                           |
| `make install-test-backend` | Install the pinned CPU-only backend test dependencies   |
| `make test-backend`         | Run FastAPI endpoint tests without GPU or model weights |
| `make build`                | Build Angular frontend for production                   |
| `make serve`                | Build frontend + start production server                |
| `make clean-jobs`           | Remove processed job data                               |
| `make clean`                | Remove all generated files                              |

For technical notes on the GPU inference pipeline optimizations, see
[PERFORMANCE.md](PERFORMANCE.md).

## What's next for Aneurism detection with MarkRCNN

We are giving the challengers the trained model, which they can reuse. This
would prove useful if they mark the frames of the ecographies, because even
though we asked for help, they are professionals and can read an ecography
proficiently. Also, we are giving them a GUI and all the scripts used for the
application.

![32](https://user-images.githubusercontent.com/44567202/208294460-f8bd49dd-c2c4-4dbf-b316-3fedd989bd9b.jpg)

![photo1671360246](https://user-images.githubusercontent.com/44567202/208294473-3b2da637-5504-4750-8ea9-06e50e139eaa.jpeg)

![photo1671360243](https://user-images.githubusercontent.com/44567202/208294474-817252af-eeb3-499b-8ffa-e6333b68efe0.jpeg)
