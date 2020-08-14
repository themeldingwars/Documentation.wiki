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
* 18: [[EnterZoneAck|GameServer/Matrix/EnterZoneAck]]
* 19: [[ExitZoneAck|GameServer/Matrix/ExitZoneAck]]
* 20: [[KeyframeRequest|GameServer/Matrix/KeyframeRequest]]
* 21: [[DEV_ExecuteCommand|GameServer/Matrix/DEV_ExecuteCommand]]
* 22: [[Referee_ExecuteCommand|GameServer/Matrix/Referee_ExecuteCommand]]
* 23: [[RequestPause|GameServer/Matrix/RequestPause]]
* 24: [[RequestResume|GameServer/Matrix/RequestResume]]
* 25: [[ClientStatus|GameServer/Matrix/ClientStatus]]
* 26: [[ClientPreferences|GameServer/Matrix/ClientPreferences]]
* 27: [[SynchronizationResponse|GameServer/Matrix/SynchronizationResponse]]
* 28: [[SuperPing|GameServer/Matrix/SuperPing]]
* 29: [[StressTestMasterObject|GameServer/Matrix/StressTestMasterObject]]
* 30: [[ServerProfiler_RequestNames|GameServer/Matrix/ServerProfiler_RequestNames]]
* 31: [[LogInstrumentation|GameServer/Matrix/LogInstrumentation]]
* 32: [[RequestSigscan|GameServer/Matrix/RequestSigscan]]
* 33: [[SendEmergencyChat|GameServer/Matrix/SendEmergencyChat]]
* 34: [[SigscanData|GameServer/Matrix/SigscanData]]
* 35: [[WelcomeToTheMatrix|GameServer/Matrix/WelcomeToTheMatrix]]
* 36: [[Announce|GameServer/Matrix/Announce]]
* 37: [[EnterZone|GameServer/Matrix/EnterZone]]
* 38: [[UpdateZoneTimeSync|GameServer/Matrix/UpdateZoneTimeSync]]
* 39: [[HotfixLevelChanged|GameServer/Matrix/HotfixLevelChanged]]
* 40: [[ExitZone|GameServer/Matrix/ExitZone]]
* 41: [[MatrixStatus|GameServer/Matrix/MatrixStatus]]
* 42: [[MatchQueueResponse|GameServer/Matrix/MatchQueueResponse]]
* 43: [[MatchQueueUpdate|GameServer/Matrix/MatchQueueUpdate]]
* 44: [[FoundMatchUpdate|GameServer/Matrix/FoundMatchUpdate]]
* 45: [[ChallengeJoinResponse|GameServer/Matrix/ChallengeJoinResponse]]
* 46: [[ChallengeInvitation|GameServer/Matrix/ChallengeInvitation]]
* 47: [[ChallengeInvitationSquadInfoAck|GameServer/Matrix/ChallengeInvitationSquadInfoAck]]
* 48: [[ChallengeInvitationCancel|GameServer/Matrix/ChallengeInvitationCancel]]
* 49: [[ChallengeInvitationResponse|GameServer/Matrix/ChallengeInvitationResponse]]
* 50: [[ChallengeKicked|GameServer/Matrix/ChallengeKicked]]
* 51: [[ChallengeLeave|GameServer/Matrix/ChallengeLeave]]
* 52: [[ChallengeRosterUpdate|GameServer/Matrix/ChallengeRosterUpdate]]
* 53: [[ChallengeReadyCheck|GameServer/Matrix/ChallengeReadyCheck]]
* 54: [[ChallengeMatchParametersUpdate|GameServer/Matrix/ChallengeMatchParametersUpdate]]
* 55: [[ChallengeMatchStarting|GameServer/Matrix/ChallengeMatchStarting]]
* 56: [[ForceUnqueue|GameServer/Matrix/ForceUnqueue]]
* 57: [[SynchronizationRequest|GameServer/Matrix/SynchronizationRequest]]
* 58: [[GamePaused|GameServer/Matrix/GamePaused]]
* 59: [[SuperPong|GameServer/Matrix/SuperPong]]
* 60: [[ServerProfiler_SendNames|GameServer/Matrix/ServerProfiler_SendNames]]
* 61: [[ServerProfiler_SendFrame|GameServer/Matrix/ServerProfiler_SendFrame]]
* 62: [[ZoneQueueUpdate|GameServer/Matrix/ZoneQueueUpdate]]
* 63: [[DebugLagSampleSim|GameServer/Matrix/DebugLagSampleSim]]
* 64: [[DebugLagSampleClient|GameServer/Matrix/DebugLagSampleClient]]
* 65: [[LFGMatchFound|GameServer/Matrix/LFGMatchFound]]
* 66: [[LFGLeaderChange|GameServer/Matrix/LFGLeaderChange]]
* 67: [[ReceiveEmergencyChat|GameServer/Matrix/ReceiveEmergencyChat]]
* 68: [[UpdateDevZoneInfo|GameServer/Matrix/UpdateDevZoneInfo]]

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
    * 87: [[JobLedgerEntriesUpdate|GameServer/GSS/JobLedgerEntriesUpdate]]