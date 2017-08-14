An SNG-File in itself is pretty simple. It consists of a song header (Song ID, Song name, Song length, Song TPS, Song height/layers) and a body consisting of notes/pauses. Inspired by the NBS file format (http://www.stuffbydavid.com/mcnbs/format)

Song header:
- Song ID (4 bytes, Integer) - The song ID (Varies for every server as IDs are automatically set)
- Song name (4 bytes length, x bytes name, String) - The song name
- Song length (4 bytes, Integer) - The song's length in ticks. Can be calculated later
- Song TPS (2 bytes, Short) - The song's ticks per second multiplied by 100
- Song height (1 byte, Byte) - The song's height/layers

Song body:
- First data byte (1 byte, Byte):