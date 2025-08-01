# root-me-cracking-ELF-MIPS-Basic: A Totally Serious Research Journal

---

## Abstract

In this highly caffeinated research, we bravely explore the mysterious world of MIPS binaries, armed with questionable tools and even more questionable life choices. Our goal: to crack the uncrackable, or at least to look cool while trying.

---

## Materials & Methods

- **IDA**: Because opening binaries with Notepad is a cry for help.
- **Music Playlist**: Debugging is 20% skill, 80% background beats. [YouTube Music](https://music.youtube.com/playlist?list=PLsaTaTh7fDWEq_JMpTKHqwNzmM3tDFQFy&si=RsgwNSH1G1gUVFfa)
- **Energy Drinks**: For when you need your heart rate to match your CPU clock speed.

---

## Experiment 1: Initial Observations

As tradition dictates, I usually open the program and poke around. But this time, it's MIPS. New CPU arch, new headaches. Sure, we could use QEMU and run it, but what's the fun in that? Let's see what IDA has to say.

---

## Data Collection

```c
int __fastcall main(int argc, const char **argv, const char **envp)
{
  int i; // [sp+18h] [+18h] BYREF
  char v5[4]; // [sp+1Ch] [+1Ch] BYREF
  char v6; // [sp+20h] [+20h]
  char v7; // [sp+21h] [+21h]
  char v8; // [sp+22h] [+22h]
  char v9; // [sp+23h] [+23h]
  char v10; // [sp+2Dh] [+2Dh]
  char v11; // [sp+2Eh] [+2Eh]
  int v12; // [sp+60h] [+60h]
  int v13; // [sp+64h] [+64h]

  puts("crack-me for Root-me by s4r");
  puts("Enter password please");
  fgets(v5, 64, stdin);
  v5[strlen(v5) - 1] = 0;
  if ( strlen(v5) != 19 )
    goto LABEL_21;
  for ( i = 8; i < 17; ++i )
  {
    if ( v5[i] != 'i' )
      goto LABEL_21;
  }
  if ( v11 == 's'
    && v10 == 'p'
    && v9 == 'm'
    && v5[2] == 'n'
    && v8 == 'n'
    && v5[0] == 'c'
    && v5[1] == 'a'
    && v5[3] == 't'
    && v6 == 'r'
    && v7 == v6 + 3 )
  {
    sub_4007C0();
  }
  else
  {
LABEL_21:
    sub_400814();
    v12 = 0;
    return 0;
  }
  return v13;
}
```

---

## Analysis

And just like that, the password is basically waving at us from the code. If we connect the dots (or, well, the characters) from the if statement, we get:

- The start: `cantrunm`
- The end: `s`
- The middle: a for loop demanding every character is `i`

So, the password is 19 characters, and looks like this:

```
cantrunmiiiiiiiiips
```

---

## Results

Entered the password on the site.  
Result: Success! (And a small dopamine hit.)

---

## Conclusion

Reverse engineering MIPS binaries is 10% skill, 90% pretending you know what you're doing. Also, caffeine helps. A lot.

---