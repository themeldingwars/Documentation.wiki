	[MessageID(4)]
	struct TimeSyncRequest {
		ControlPacket BaseHeader;
		ulong ClientTime;
	}