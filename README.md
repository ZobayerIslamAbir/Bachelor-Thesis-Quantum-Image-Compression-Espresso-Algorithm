# quantum-image-compression-espresso-algorithm
Undergraduate thesis on quantum image compression using the Espresso algorithm, exploring quantum image representation and quantum circuit optimization.
# Quantum Image Compression Using Espresso Algorithm

A research-oriented Senior Design Project exploring quantum image representation and image compression through the Espresso algorithm, with a focus on reducing unnecessary quantum gates and simplifying quantum circuits.

## Project Overview

This project investigates the application of quantum computing concepts to image compression. It explores how quantum image representations and circuit optimization techniques can be used to represent and process image data.

The primary objective was to apply the Espresso algorithm to minimize redundant quantum gates in the image-processing circuit, aiming to reduce circuit complexity, compilation time, and computational requirements.

The project was conducted as part of the **CSE499 Senior Design Project** at North South University, Bangladesh.

## Objectives

- Explore quantum computing concepts and their applications in image processing.
- Study quantum image representation techniques, including FRQI, NEQR, and GQIR.
- Represent input image data in a quantum circuit.
- Apply the Espresso algorithm to reduce unnecessary quantum gates.
- Investigate the effects of circuit optimization on image compression and reconstruction.
- Examine compression ratios, computational complexity, and reconstruction limitations.

## Methodology

The project followed a sequence of image processing and quantum circuit optimization steps:

1. **Input Image:** Select an image for the compression experiment.
2. **Preprocessing:** Prepare the input image for quantum representation.
3. **Quantization:** Process image information before encoding.
4. **Quantum Image Representation:** Explore quantum image encoding approaches, including FRQI and NEQR.
5. **Espresso Algorithm:** Apply circuit optimization to reduce unnecessary quantum gates and simplify the circuit.
6. **Quantum Compression and Decompression:** Process the encoded image and reconstruct the output image.
7. **Evaluation:** Examine compression ratios, circuit complexity, and reconstruction accuracy.

## Quantum Image Representation

The report discusses three quantum image representation approaches:

- **FRQI (Flexible Representation of Quantum Images):** A method for representing image information using quantum states.
- **NEQR (Novel Enhanced Quantum Representation):** A quantum representation approach for encoding image pixel information.
- **GQIR (Generalized Quantum Image Representation):** A generalized approach to representing image data in a quantum framework.

The experimental methodology initially uses an 8×8 input image to explore quantum image representation and circuit construction.

## Espresso Algorithm and Circuit Optimization

The central focus of this project is applying the Espresso algorithm to simplify quantum circuits.

The report describes reducing redundant quantum gates and using alternative quantum gate operations where appropriate. For example, it discusses replacing unnecessary repeated Hadamard operations and considering gates such as CNOT and Pauli gates.

The intended benefits include:

- Reduced number of unnecessary quantum gates.
- Simplified quantum circuit structure.
- Lower circuit complexity.
- Reduced compilation time.
- Potential improvements in processing efficiency.

## Tools and Technologies

- **Programming Language:** Python
- **Quantum Computing Framework:** Qiskit
- **Numerical Processing:** NumPy
- **Image Processing:** PIL (Pillow)
- **Visualization:** Matplotlib
- **Development Environment:** Google Colab

## Results and Findings

The project investigated the effects of applying the Espresso algorithm to quantum image compression.

The thesis reports the following compression-ratio ranges:

| Image category | Reported compression ratio |
|---|---:|
| Lena image | 6.67%–31.62% |
| Single-digit images | 68.75%–90.63% |

The study also discusses reductions in input size and time complexity through quantum circuit optimization.

However, the reconstruction process did not consistently produce an exact match with the original image. This highlighted the importance of improving decompression accuracy and refining the reconstruction process.

## Limitations

- Exact reconstruction of the original image was not consistently achieved.
- The experiments were limited in scale, beginning with an 8×8 input image.
- Practical quantum image processing remains challenging due to quantum hardware and implementation constraints.
- Further optimization and evaluation are needed to establish scalability and reconstruction accuracy.

## Future Work

- Improve image reconstruction and decompression accuracy.
- Investigate quantum circuit optimization techniques further.
- Evaluate the approach using larger image dimensions.
- Explore improvements in quantum image representation.
- Conduct more extensive comparisons with conventional image compression methods.

## Project Information

| Field | Details |
|---|---|
| Project Type | Senior Design Project |
| Course | CSE499 |
| Institution | North South University |
| Department | Electrical and Computer Engineering |
| Academic Term | Summer 2023 |
| Supervisor | Dr. Mahdy Rahman Chowdhury |
| Project Members | Zobayer Islam Abir, Jannatul Ferdous Mim, AKM Anisur Rahman |

## Academic Context

This project provided an opportunity to explore the intersection of quantum computing, image processing, and algorithmic optimization. It involved studying quantum image representation techniques, working with quantum circuits, and investigating the potential of circuit optimization for image compression.

*This repository is intended to document the academic project, its methodology, implementation, and findings.*
