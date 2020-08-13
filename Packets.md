# Packet Definition List

	struct PacketHeader {
		uint SocketID;
	}

## MatrixServer
	struct MatrixPacketHeader {
		PacketHeader BaseHeader;
		char[4] MessageID;
	}
* [[HEHE|MatrixServer/HEHE]]
* [[POKE|MatrixServer/POKE]]
* [[KISS|MatrixServer/KISS]]
* [[HUGG|MatrixServer/HUGG]]
* [[ABRT|MatrixServer/ABRT]]

## GameServer
	struct GamePacketHeader {
		PacketHeader BaseHeader;
		
		// CCRRSLLLLLLLLLLL
		byte Channel;	// 2 bits
		byte ResendCount;	// 2 bits
		bool IsSplit;	// 1 bit
		ushort Length;	// 11 bits
		
		// If Channel == 1 || Channel == 2 || Channel == 3
		ushort SequenceNumber;
	}
### GameServer - Control
	struct ControlPacket{
		GamePacketHeader BaseHeader;
		byte MessageID;
	}
* [[CloseConnection|GameServer/Control/CloseConnection]]
* [[MatrixAck|GameServer/Control/MatrixAck]]
* [[ReliableGSSAck|GameServer/Control/ReliableGSSAck]]
* [[TimeSyncRequest|GameServer/Control/TimeSyncRequest]]
* [[TimeSyncResponse|GameServer/Control/TimeSyncResponse]]
* [[MTUProbe|GameServer/Control/MTUProbe]]

### GameServer - Matrix
	struct MatrixPacket{
		GamePacketHeader BaseHeader;
		byte MessageID;
	}
* [[Login|GameServer/Matrix/Login]]

### GameServer - GSS
	struct GSSPacket{
		GamePacketHeader BaseHeader;
		byte ControllerID;
		ulong EntityID; // 7 bytes
		byte MessageID;
	}
* [[ArcCompletionHistoryUpdate|GameServer/GSS/ArcCompletionHistoryUpdate]]