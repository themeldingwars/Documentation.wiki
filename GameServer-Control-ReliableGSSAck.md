	[MessageID(3)]
	struct ReliableGSSAck {
		ushort MyNextSequenceNumber;
		ushort AckForYourSequenceNumber;
	}