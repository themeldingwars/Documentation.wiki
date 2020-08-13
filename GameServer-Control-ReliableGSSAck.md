	[MessageID(3)]
	struct ReliableGSSAck {
		ControlPacket BaseHeader;
		ushort MyNextSequenceNumber;
		ushort AckForYourSequenceNumber;
	}