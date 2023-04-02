Mechangelo: Light Painting Robot

Mechangelo is an interactive art project that combines physical art with robotic manipulation and computer vision techniques. The project is built using SwiftUI on the frontend and Python, OpenCV, and Robot interface libraries on the backend. It also leverages services like Firebase and GitHub, and uses the uArm Python SDK to control the robot arm.

The project allows users to transform their 2D sketches into light paintings using an iOS drawing application. After making all their edits, the user orders the image to be light-painted, and the robotic arm (uArm) converts the image to GCode using contours extraction and computer vision techniques. The light painting is then captured by a long exposure camera and sent back to the user's device, completing the feedback loop.

Mechangelo reduces the barrier to entry for light painting, making it an accessible and immersive experience for artists and light-painting enthusiasts alike. The project also pushes the boundaries of what light paintings can be created, as it allows for precise and accurate movements of the robotic arm, resulting in stunning and unique light paintings.

The project is hosted on GitHub and is open source, allowing for community contributions and improvements. It also makes use of services like Firebase for real-time data synchronization and GitHub for version control and collaboration.

In summary, Mechangelo is a unique and innovative project that explores the intersection between physical art and technology, using SwiftUI, Python, OpenCV, and Robot interface libraries on the backend, and services like Firebase and GitHub. It provides an interactive and immersive experience for light-painting enthusiasts, reduces the barrier to entry for light painting, and inspires the creation of more interactive and innovative art projects.

Here is a step-by-step guide on how to set up the Mechangelo project:

Clone the project from GitHub using the command: git clone https://github.com/yourusername/Mechangelo.git

Install the necessary dependencies for the iOS app. This includes Xcode and SwiftUI, which can be installed from the App Store on a Mac.

Install Python and the necessary libraries for the backend. This includes OpenCV, the Robot interface libraries, and the uArm Python SDK. You can use pip to install these libraries, for example: pip install opencv-python.

Create a Firebase project and configure it with the necessary credentials for authentication and real-time data synchronization. The Firebase SDK can be added to the iOS app using Cocoapods.

Set up a long exposure camera and connect it to your computer.

Connect the uArm robotic arm to your computer using a USB cable and ensure that it is recognized by your system.

Test the robotic arm and camera by running a simple script that moves the arm and captures a photo.

Run the Mechangelo project and ensure that it is working as expected. This involves starting the iOS app, drawing a 2D sketch, ordering the image to be light-painted, and verifying that the robotic arm moves and creates a light painting that is captured by the camera and sent back to the app.

Once the Mechangelo project is set up, you can explore its source code and make modifications as needed. You can also contribute to the project by submitting pull requests or issues on GitHub.