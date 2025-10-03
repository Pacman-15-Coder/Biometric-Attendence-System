#Biometric Attendence system
A robust, single-file biometric core for a classroom attendance system.

Features:
- Primary matching: face embeddings using the `face_recognition` library (recommended for accuracy).
- Fallback matching: perceptual hashing (pHash + aHash) if face_recognition isn't available or faces cannot be encoded.
- SQLite storage for users and attendance. Face embeddings saved as binary (numpy .npy -> BLOB) and image path stored.
- Enrollment helpers (from PIL Image or image path), matching helpers, attendance marking, streak calculation, export, delete.
- Good error handling, configurable thresholds, and logging-like prints (no external logging package required).

Dependencies:
- pillow
- numpy
- face_recognition (optional but strongly recommended)
- opencv-python (only if you want to capture webcam images elsewhere; not required here)

Usage (example):
>>> import biometric_core as core
>>> core.init_db()
>>> core.enroll_user_from_path('Alice', 'alice1.jpg')
>>> match = core.find_best_match_from_path('scan.jpg')
>>> if match: core.mark_attendance(match['user_id'])

Security note: This is a demo. For production, follow privacy laws, secure the DB, and use hardware-backed templates.
