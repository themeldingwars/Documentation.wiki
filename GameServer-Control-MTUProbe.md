	[MessageID(6)]
	struct MTUProbe {
		ControlPacket BaseHeader;
		byte[WholePacket] Fill;
	}