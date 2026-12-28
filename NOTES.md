# koukero: Gregg shorthand translator (ideas)

*Name:* Finnish for a squiggle or curlicue.
Other candidates: `ungregg`, `greggle`, `pikakyna` ("quick pen"), `stroke-to-speech`.

## Possible directions
| Version | Difficulty |
|---|---|
| Recognise single dictionary words | Moderate; good first milestone |
| Recognise my own or anyone's handwritten words | Hard |
| Read sentences or pages of notes | Very hard |
| English text to shorthand strokes | Separate problem; easy by lookup, harder for unknown words |

- **Fun twist:** the pikseli arm writes Gregg shorthand from typed text.

## A sensible start
Train a small image-to-sequence model that outputs the shorthand spelling, then
map that to English with a dictionary, so it can attempt unseen words.

## Things to remember
- Shorthand encodes sounds, relies on stroke length and curvature, and omits
  things, so context matters.
- The dataset below is Pre-Anniversary Gregg (1916); later editions differ.
- Others have worked on recognition already.
- CV: shows model training and evaluation, adds little to the robotics story.

## Open questions
- [ ] Shorthand to text, text to shorthand, or both?
- [ ] Do I write Gregg myself? Which edition?

## Links
- Dataset, about 15,800 word images, MIT licence:
  https://huggingface.co/datasets/grascii/gregg-preanniversary-words
- Zhai et al., optical Gregg shorthand recognition:
  https://link.springer.com/chapter/10.1007/978-3-030-00794-2_24
- Augmentation study on a Swedish shorthand:
  https://arxiv.org/pdf/2303.02761

---

## Other names we liked
- Robot arm: **pikseli** (chosen)
- Indoor SLAM and floorplan: `pohjakuva`, `roomtrace`
