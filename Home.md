Perfect configuration:

Resources:
- PropBank 1.7 (pb17)
- PropBank Ontonotes 5 (pbon5)
- NomBank 1.0 (nb10)
- VerbNet 3.2 (vn32)
- FrameNet 1.5 (fn15)
- FrameNet 1.6 (fn16)
- SemLink 1.2.2c (sl122c)

Mappings:
- nb10 -> pb17,pbon5 (nb10)
- nb10 -> vn32 (nb10)
- pb17 -> vn32 (pb17)
- pbon5 -> vn32 (pbon5)
- pbon5 -> fn15 (pbon5)
- vn32 -> wn31,ili,wn30 (vn32)
- vn32 -> fn15 (semlink)
- vn32 -> pb17 (semlink)
- vn32 -> on5 (vn32)
- fn15 -> fn16 (fn16)
