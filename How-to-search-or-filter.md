In general, full text search, numeric comparison and date-time comparison is supported:

- `level:`, `level=`, `level>`, `level<`, `level>=`, `level<=`, `level:NULL`
  - level, hLevel (Hanzi level), srsLevel, rightStreak, wrongStreak, maxRight, maxWrong
- `tag:` (full text search), `tag=` (exact)
  - tag, hint, mnemonic, simplified, traditional, chinese, pinyin, reading, english, translation
  - Supported pinyin format is either `pin yin` or `pin1 yin1`
- `nextReview>`, `nextReview<`, `nextReview>=`, `nextReview<=`, `nextReview:` (i.e. +/- 0.5)
  - nextReview, lastRight, lastWrong, createdAt, updatedAt

In addition, the following prefixes are supported

- `?` - `OR <clause>`
- `-` - `NOT <clause>`