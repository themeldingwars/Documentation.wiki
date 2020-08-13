	[MessageID(2)]
	struct MatrixAck {
		ushort MyNextSequenceNumber;
		ushort AckForYourSequenceNumber;
	}