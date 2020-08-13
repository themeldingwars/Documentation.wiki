# Packet Definition List

	struct PacketHeader {
		uint SocketID;
	}

## MatrixServer
	struct MatrixPacketHeader {
		uint SocketID;
		char[4] MessageID;
	}
* [[HEHE|MatrixServer/HEHE]]
* [[POKE|MatrixServer/POKE]]
* [[KISS|MatrixServer/KISS]]
* [[HUGG|MatrixServer/HUGG]]
* [[ABRT|MatrixServer/ABRT]]

## GameServer
	struct GamePacketHeader {
		uint SocketID;
		
		// CCRRSLLLLLLLLLLL
		byte Channel;	// 2 bits
		byte ResendCount;	// 2 bits
		bool IsSplit;	// 1 bit
		ushort Length;	// 11 bits
		
		// If Channel == 1 || Channel == 2 || Channel == 3
		ushort SequenceNumber;
	}
### GameServer - Control
* [[CloseConnection|GameServer/Control/CloseConnection]]
* [[MatrixAck|GameServer/Control/MatrixAck]]
* [[ReliableGSSAck|GameServer/Control/ReliableGSSAck]]
* [[TimeSyncRequest|GameServer/Control/TimeSyncRequest]]
* [[TimeSyncResponse|GameServer/Control/TimeSyncResponse]]
* [[MTUProbe|GameServer/Control/MTUProbe]]

### GameServer - Matrix
* [[Login|GameServer/Matrix/Login]]

### GameServer - GSS
* [[ArcCompletionHistoryUpdate|GameServer/GSS/ArcCompletionHistoryUpdate]]