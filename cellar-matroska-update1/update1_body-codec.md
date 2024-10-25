# New Codec Mapping

This documents adds the following codec mappings, with the same definition format as in [@!I-D.ietf-cellar-codec].

## A_AC4

Codec ID: A_AC4

Codec Name: Digital Audio Compression AC-4

Description: Each Matroska frame corresponds to a "Raw AC-4 frame" as defined in Section 4.2 of [@!ETSI-TS103-190-1].

Initialization: The `CodecPrivate` consists of the `ac4_dsi()` structure described in table E.4 of [@!ETSI-TS103-190-1].

## A_MPC

Codec ID: A_MPC

Codec Name: MPC (musepack) SV8

Description: The main developer for musepack has requested that we wait until the SV8 framing has been fully defined
for musepack before defining how to store it in Matroska. See [@!Musepack].

