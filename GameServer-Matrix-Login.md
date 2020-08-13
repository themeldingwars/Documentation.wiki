	[MessageID(17)]
	struct LoginPacket {
		byte Unk1;
		ushort ClientVersion;
		uint Unk2;
		ulong CharacterGUI;
		byte[12] Unk3;
		byte[35] Red5Sig2; // From Web Requests to ClientAPI
		byte[370] Red5Sig1;    // From Web Requests to ClientAPI
	}