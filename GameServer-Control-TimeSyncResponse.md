	[MessageID(5)]
	struct TimeSyncResponse {
		ulong ClientTime; // Unix millis?
		ulong ServerTime; // UTC Unix TS micros?
	}