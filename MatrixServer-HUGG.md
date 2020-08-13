	[MessageID("HUGG")]
	struct Hugg {
		MatrixPacketHeader BaseHeader;
		ushort SequenceStart;
		ushort GameServerPort;
	}