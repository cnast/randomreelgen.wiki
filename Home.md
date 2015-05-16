##Structure of a reel
    * A reel is written in 4/4 time.
    * A tune has 2 turns.
    * A turn has 2 lines.
    * A line has 4 measures.
    * A measure has a total of four counts.
    * A measure contains notes.
    * A note has duration and tone.

##Structure of tone
    * Every note has a duration and a tone.
    * Duration is a numeric value (float).
    * Tone is a letter value determined by the key signature.
    * Common key signatures for fiddle music are:
    ** G (notes: G, A, B, C, D, E, F#, G)
    ** D (notes: D, E, F#, G, A, B, C#, D)
    * List of possible tones for first iteration:
    ** G, A, B, C, D, E, Fs, G

##Structure of duration
    * Counts can include:
        * whole notes: 4 counts
        * dotted half note: 3 counts
        * half notes: 2 counts
        * dotted quarter note: 1.5 counts
        * quarter notes: 1 count
        * eighth notes: 0.5 counts
        * sixteenth notes: 0.25 counts
        * cuts: three note combination totalling 1 count --> the same note played three times, quickly
        * triplets: three note combination totalling 1 count --> usually three different notes, or starting and ending on the same note with the middle note being a tone/semitone higher or lower

##Random choice where elements have different probability
    - generate a random number where not all elements are as probable
    - i.e. don't choose whole, half, or dotted half very often
    - From numpy library:
    - np.random.choice(5, 3, replace=False, p=[0.1, 0, 0.3, 0.6, 0]) array([2, 3, 0])
    - --> in the range from 0 to 5, choose three elements. p= refers to how often each element [0,5) will occur.

##Possible notes
    *W
        * whole notes: 4 counts
    * DH
        * dotted half note: 3 counts
    * H
        * half notes: 2 counts
    * DQ
        * dotted quarter note: 1.5 counts
    * Q
        * quarter notes: 1 count
    * E
        * eighth notes: 0.5 counts
    * S
        * sixteenth notes: 0.25 counts
    * C
        * cuts: three note combination totalling 1 count --> always the same note played three times, quickly
    * T
        * triplets: three note combination totalling 1 count --> usually three different notes

##Possible elements (each element sums to 2 counts)
    * H
    * DQ + E
    * Q + Q
    * Q + C
    * Q + T
    * Q + E + E
    * E + E + Q
    * E + Q + E

##Plan
    * Store measure in list of lists
    * Duration of all elements sum to 2 counts
    * Generate measure of 2 elements
    * Turn is 8 measures: generate turn of 8 measures
    * Later, consider making measure 8 same as measure 4
    * Assign tones to each note in measure (or turn?)
    * based on key signature.
    * To begin, hard-code key signature G [G, A, B, C, D, E, F#, G] --> use dictionary
    * Later, add other key signatures: D, A