# Anvira Notes 1.2.48

Much better Tagalog and Taglish in lecture recording.

## Fixed
- **Filipino is no longer translated into English:** Taglish read each part twice, once as English and once as Tagalog, and kept the reading it was "surer" of. The English reading translates Filipino speech into English, and it sometimes won. Taglish is now read once, as Tagalog, which keeps English sentences in English and Filipino in Filipino, exactly as spoken.
- **Fewer wrong words in Tagalog:** the app gave the speech model a list of Filipino words as a hint, and that hint made it worse. Without it, on real Filipino speech, "Most accurate" got 11.5% of words wrong, down from 19.6%.
- **No more words split in two:** long words such as "kailangan" sometimes came out as "kail angan", because the speech model can end a line in the middle of a word. The two halves are now joined.
- **Taglish keeps up:** reading each part once makes Taglish about twice as fast, so the finished text no longer falls behind the speaker on most PCs.
- **Live text in Tagalog without hints:** the grey live text no longer gets hints, which made the small live model worse in Tagalog. It is still rough (about half the words right), and the finished text replaces it a few seconds later.
- **Falling behind in Tagalog:** if "Most accurate" cannot keep up, the app now offers Balanced instead of Fast, because Fast gets about half of Tagalog words wrong.

Your notes, recordings, models and settings are kept.
