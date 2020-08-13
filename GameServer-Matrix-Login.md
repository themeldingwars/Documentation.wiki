	[MessageID(17)]
	struct LoginPacket {
		byte Unk1;
		ushort ClientVersion;
		byte[24] Unk;	// GUID somewhere? does not match session id from web requests
		byte[35] Red5Sig2;	// From Web Requests to ClientAPI
		byte[370] Red5Sig1;	// From Web Requests to ClientAPI
	}