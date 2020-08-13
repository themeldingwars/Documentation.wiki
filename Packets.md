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

## GameServer - Control
* [[CloseConnection|GameServer/Control/CloseConnection]]
* [[MatrixAck|GameServer/Control/MatrixAck]]
* [[ReliableGSSAck|GameServer/Control/ReliableGSSAck]]
* [[TimeSyncRequest|GameServer/Control/TimeSyncRequest]]
* [[TimeSyncResponse|GameServer/Control/TimeSyncResponse]]
* [[MTUProbe|GameServer/Control/MTUProbe]]

## GameServer - Matrix
* [[Login|GameServer/Matrix/Login]]

## GameServer - GSS
* [[ArcCompletionHistoryUpdate|GameServer/GSS/ArcCompletionHistoryUpdate]]