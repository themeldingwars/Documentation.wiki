# Packet Definition List
_Note: The code below is not meant to be functional. It is only used as a way to convey the layout of the data._

	struct PacketHeader {
		[BigEndian]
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
		
		[BigEndian]
		ushort PacketInfo;
		// CCRRSLLLLLLLLLLL
		// byte Channel;	// 2 bits
		// byte ResendCount;	// 2 bits
		// bool IsSplit;	// 1 bit
		// ushort Length;	// 11 bits
		
		// If Channel == 1 || Channel == 2 || Channel == 3
		[BigEndian]
		ushort SequenceNumber;
	}
### GameServer - Control
	struct ControlPacket{
		GamePacketHeader BaseHeader;
		byte MessageID;
	}
* 0: [[CloseConnection|GameServer/Control/CloseConnection]]
* 2: [[MatrixAck|GameServer/Control/MatrixAck]]
* 3: [[ReliableGSSAck|GameServer/Control/ReliableGSSAck]]
* 4: [[TimeSyncRequest|GameServer/Control/TimeSyncRequest]]
* 5: [[TimeSyncResponse|GameServer/Control/TimeSyncResponse]]
* 6: [[MTUProbe|GameServer/Control/MTUProbe]]

### GameServer - Matrix
	struct MatrixPacket{
		GamePacketHeader BaseHeader;
		byte MessageID;
	}
* 17: [[Login|GameServer/Matrix/Login]]

### GameServer - GSS
	struct GSSPacket{
		GamePacketHeader BaseHeader;
		byte ControllerID;
		[BigEndian]
		ulong EntityID; // 7 bytes
		byte MessageID;
	}
* Controller: Generic (0) - Entity: InstanceID
    * 86: [[ArcCompletionHistoryUpdate|GameServer/GSS/ArcCompletionHistoryUpdate]]