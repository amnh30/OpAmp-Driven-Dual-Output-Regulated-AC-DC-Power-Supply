# Op-Amp Driven Dual-Output Regulated AC-DC Power Supply

Hardware design for a dual-output regulated power supply built around an
op-amp regulator stage: mains AC in, rectified and filtered, then regulated to
two outputs.

This repo holds the Altium schematic and PCB design files plus PDFs of the
sheets, not firmware.

## Structure

- `op_amp.PrjPcb`, `op_amp.PrjPcbStructure`, `op_amp.OutJob` — Altium project,
  its file structure and the output job used to generate the PDFs.
- `Sheet1.SchDoc` — schematic.
- `PCB1.PcbDoc`, `PCB2.PcbDoc` — the two board layouts; `PCB1.PcbDoc.htm` is an
  exported view of the first.
- `Sheet1.pdf`, `PCB.pdf`, `PCBNEW.pdf`, `mirror.pdf` — exported schematic and
  layout PDFs.

## Open it

Needs Altium Designer. Open `op_amp.PrjPcb` for the schematic and both layouts,
or read the PDFs if you only want to see the design.

## Safety

This is a mains-powered design. The board was a course project and has not been
reviewed or certified for production use; do not build it and plug it into mains
without proper isolation and testing.

## License

No license file: these are hardware design files, not source code.
