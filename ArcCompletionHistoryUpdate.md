	[MessageID(86)]
	struct ArcCompletionHistoryUpdate {
		byte NumEntries;
		Entry[NumEntries] Entries;
	}

	struct Entry {
		uint[4] Unk;
	}