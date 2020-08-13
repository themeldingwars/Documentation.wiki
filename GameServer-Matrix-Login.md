	[MessageID(17)]
	struct LoginPacket {
		public byte Unk1;
		public ushort ClientVersion;
		public byte[24] Unk;	// GUID somewhere? does not match session id from web requests
		public byte[35] Red5Sig2;	// From Web Requests to ClientAPI
		public byte[370] Red5Sig1;	// From Web Requests to ClientAPI
	}