RSA: beginner's luck (Easy)
===========================

How to upload this challenge to a CTF platform (e.g., CTFd):
1. Create a new challenge on the platform:
   - Title: RSA: beginner's luck
   - Category: Crypto / RSA
   - Points: 100-200 (choose per your scoring)
   - Description: Copy the "Description" section from challenge.txt
2. Attach files:
   - Upload the file `challenge.txt` (contains n, e, c).
   - Optionally add `hint.txt` or extra files.
3. Set the flag for the challenge:
   - Flag: FLAG{EASY_RSA}
   - Set it in the admin panel (for CTFd: "Flag Type" -> "static" -> paste the flag).
4. Add a hint:
   - Example hint: "Try trial division or check for small prime factors (like 65537)."
5. Test:
   - Use the challenge interface (not admin) to solve and verify the flag is accepted.
6. Distribute:
   - Publish the challenge or include it in your event.

Alternative hosting for the encrypted file:
- You can attach files directly in the challenge page (recommended).
- Or host them on GitHub/Gist, Google Drive (public link), or an S3 bucket — then paste the link in the challenge description.

Notes on security:
- This challenge uses small prime factors intentionally for education. Never use such small RSA in production.

Files in this package:
- challenge.txt   (give to contestants)
- solution.txt    (SPOILER — keep private)
- README.md       (this file)
