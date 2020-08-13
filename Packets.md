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
* [[CloseConnection|GameServer/Control/CloseConnection]] (MsgID: 0)
* [[MatrixAck|GameServer/Control/MatrixAck]] (MsgID: 2)
* [[ReliableGSSAck|GameServer/Control/ReliableGSSAck]] (MsgID: 3)
* [[TimeSyncRequest|GameServer/Control/TimeSyncRequest]] (MsgID: 4)
* [[TimeSyncResponse|GameServer/Control/TimeSyncResponse]] (MsgID: 5)
* [[MTUProbe|GameServer/Control/MTUProbe]] (MsgID: 6)

### GameServer - Matrix
	struct MatrixPacket{
		GamePacketHeader BaseHeader;
		byte MessageID;
	}
* [[Login|GameServer/Matrix/Login]] (MsgID: 17)

### GameServer - GSS
	struct GSSPacket{
		GamePacketHeader BaseHeader;
		byte ControllerID;
		ulong EntityID; // 7 bytes
		byte MessageID;
	}
* ControllerID = 0; Controller = Generic
    * [[ArcCompletionHistoryUpdate|GameServer/GSS/ArcCompletionHistoryUpdate]] (MsgID: 86)