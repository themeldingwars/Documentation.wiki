	[MessageID(2)]
	struct MatrixAck {
		ControlPacket BaseHeader;
		ushort MyNextSequenceNumber;
		ushort AckForYourSequenceNumber;
	}