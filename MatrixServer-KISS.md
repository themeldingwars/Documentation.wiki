	[MessageID("KISS")]
	struct Kiss {
		MatrixPacketHeader BaseHeader;
		ushort ProtocolVersion;
		ushort StreamingProtocolVersion;
	}