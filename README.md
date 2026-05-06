import cv2
import face_recognition

# Load known image
known_image = face_recognition.load_image_file("known.jpg")
known_encoding = face_recognition.face_encodings(known_image)[0]

# Start webcam
video_capture = cv2.VideoCapture(0)

while True:
    ret, frame = video_capture.read()

    # Convert frame to RGB
    rgb_frame = frame[:, :, ::-1]

    # Detect faces
    face_locations = face_recognition.face_locations(rgb_frame)
    face_encodings = face_recognition.face_encodings(rgb_frame, face_locations)

    for (top, right, bottom, left), face_encoding in zip(face_locations, face_encodings):
        
        # Compare faces
        matches = face_recognition.compare_faces([known_encoding], face_encoding)

        name = "Unknown"

        if True in matches:
            name = "Ali"  # Change name here

        # Draw rectangle
        cv2.rectangle(frame, (left, top), (right, bottom), (0, 255, 0), 2)

        # Label
        cv2.putText(frame, name, (left, top - 10),
                    cv2.FONT_HERSHEY_SIMPLEX, 0.9, (0, 255, 0), 2)

    cv2.imshow("Face Recognition", frame)

    # Exit on 'q'
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

video_capture.release()
<img width="4896" height="6528" alt="IMG_20260506_152105_279" src="https://github.com/user-attachments/assets/84777559-512d-4d21-a7bb-efe43800a9fc" />


cv2.destroyAllWindows()
