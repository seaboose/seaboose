# How did I know the restore worked?

I used a disposable Windows clone to learn what a snapshot can recover. I saved a text file, kept a recovery point and changed the contents. I wanted to see the original text again after restoring.

The changed sentence was still there when I reopened the machine. I checked the saved file on disk. It contained the new text too, so I couldn't explain the result as an old editor window.

I checked which recovery point I had selected. During another attempt, the virtualization software reported that it was still taking a snapshot and rejected the restore. I suspect the timing mattered. That message explains the rejected request. It doesn't establish why the earlier attempt left the file changed.

I ran the restore as a separate operation. Windows started, and the test file contained the original text. I checked the remaining recovery points after shutdown.

That gave me a result I could defend for one file on one clone. I didn't repeat the sign-in identity check or validate the whole machine. If I repeat the exercise, I'll save a hash of the original file and record when each operation finishes.

*I adapted this account from my lab notes with help from Codex. I left the machine details and screenshots out. This is a write-up of the earlier exercise.*
