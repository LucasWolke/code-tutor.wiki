# Architecture

This diagram outlines the simplified architecture of the Code Tutor application.
![Code Tutor Architecture](https://github.com/user-attachments/assets/7eddeda0-51b6-4539-b6a5-5a19d13cf91e)

[PlantUML Link](https://editor.plantuml.com/uml/ZLHBZzem4Bv7odyOSMbG2xcl4DfT7YehjaM4LGyh3gup0jF4Zco7PLNjV-_O40W4sbuWSkQR-HxZt1lBj2tp31uqNmkBt9OQOIZOIhCy3Aom6S90fGYBqYeDdRF2C0W3dgaoXTQZLcy6TGj-Xm50mVWlja9eZRMI5cKAqJVSsUx6j0yL0A-ZLBYMqREIZAlsyd2yG9qBoJ9ucLH73nCOh9cjdymc4CMi434JyGebQcQnlOHURwvAY_2LoJH3tU-x-eym-71KZwmUwS6HIb1l1KTpoTeB7ksGbrOeMPMH1ZhVQ-Zr1YIC2Ubc71NjMQ47ub7G4zioyZ0l136AvwKa44GREkMn-zqNUeOr3bCcLwLxSjC9S4a2FiFJS07Jv2QR7_WpKIJKmaohtJinswGsC-UyfiaCeX7FH66mQdZYSsxRQ6THksGkV7kTJf-1j2yFW4ymnumvwyoQ-eP18sheTFeDk-0EPj-J1KHaaT-vDY4lQppmtuvIhtr-Q81JA-hq7w1kzoghETAoImF6fhHSCVsXrbUuUNXzVGax5AR8sBi1GXQbTVRSSEDcNDJbz2voWOsHkUjdd46tORsJLrTJfhvZfT-OJeqloD4OojbKNbq7UP4D1NTk-bQaP7TA7m-fZ1NSV27lyo93lmg0bdUz_jfrhYz2ypPN2v6uoqe3yiAUTg9PxdjLk-ZKqSIrNu2A186FxsjXNvjSXKus5yGU_p9ttwacgXRx2Hu6zoI3lhLXy0S0)

The diagram shows the main components:

1.  **Frontend (Next.js)**: Runs in the browser, includes the Monaco Editor, Terminal, AI Chat, and the AI generation API route.
2.  **Backend Services**:
    - **Code Execution Service (Node.js)**: Handles running Java code via Docker.
    - **Language Server Service (Node.js + JDT LS)**: Provides Java language features (like autocomplete and diagnostics) to the editor via a WebSocket proxy.
3.  **External Services**: Currently uses the Gemini API for AI features.
