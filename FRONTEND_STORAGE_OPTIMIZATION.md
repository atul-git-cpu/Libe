# Frontend Storage Optimization Guide for Dashboard Data

## Problem Analysis
- Dashboard data is **~4MB** for daily view
- LocalStorage has limitations for large datasets
- Redux state can become heavy with large data
- Need efficient storage and retrieval mechanisms

## Solution: Multi-tier Storage Strategy

### 1. **Storage Tier Selection**

```typescript
// Storage configuration
interface StorageConfig {
  useIndexedDB: boolean;
  useCompression: boolean;
  maxLocalStorageSize: number; // in MB
  cacheExpiry: number; // in minutes
}

const storageConfig: StorageConfig = {
  useIndexedDB: true, // For data > 1MB
  useCompression: true, // Compress before storing
  maxLocalStorageSize: 1, // 1MB threshold
  cacheExpiry: 30, // 30 minutes
};
```

### 2. **IndexedDB Implementation**

```typescript
// indexedDBUtils.ts
class DashboardStorage {
  private dbName = 'lybi_dashboard';
  private version = 1;
  private db: IDBDatabase | null = null;

  async init(): Promise<void> {
    return new Promise((resolve, reject) => {
      const request = indexedDB.open(this.dbName, this.version);
      
      request.onerror = () => reject(request.error);
      request.onsuccess = () => {
        this.db = request.result;
        resolve();
      };
      
      request.onupgradeneeded = () => {
        const db = request.result;
        
        // Create dashboard store
        if (!db.objectStoreNames.contains('dashboard')) {
          const store = db.createObjectStore('dashboard', { keyPath: 'key' });
          store.createIndex('viewType', 'viewType', { unique: false });
          store.createIndex('libraryId', 'libraryId', { unique: false });
          store.createIndex('createdAt', 'createdAt', { unique: false });
        }
      };
    });
  }

  async storeDashboardData(
    key: string,
    data: any,
    metadata: ICacheMetadata
  ): Promise<void> {
    if (!this.db) await this.init();
    
    const transaction = this.db!.transaction(['dashboard'], 'readwrite');
    const store = transaction.objectStore('dashboard');
    
    const compressedData = metadata.compressed 
      ? this.compressData(data) 
      : data;
    
    await store.put({
      key,
      data: compressedData,
      metadata,
      createdAt: new Date(),
    });
  }

  async getDashboardData(key: string): Promise<any | null> {
    if (!this.db) await this.init();
    
    const transaction = this.db!.transaction(['dashboard'], 'readonly');
    const store = transaction.objectStore('dashboard');
    
    return new Promise((resolve, reject) => {
      const request = store.get(key);
      request.onerror = () => reject(request.error);
      request.onsuccess = () => {
        const result = request.result;
        if (!result) {
          resolve(null);
          return;
        }
        
        // Check expiry
        if (new Date() > result.metadata.expiresAt) {
          this.deleteDashboardData(key);
          resolve(null);
          return;
        }
        
        const data = result.metadata.compressed
          ? this.decompressData(result.data)
          : result.data;
          
        resolve(data);
      };
    });
  }

  private compressData(data: any): string {
    // Using LZ-string for compression
    const jsonString = JSON.stringify(data);
    return LZString.compress(jsonString);
  }

  private decompressData(compressedData: string): any {
    const jsonString = LZString.decompress(compressedData);
    return JSON.parse(jsonString);
  }

  async clearExpiredData(): Promise<void> {
    if (!this.db) return;
    
    const transaction = this.db.transaction(['dashboard'], 'readwrite');
    const store = transaction.objectStore('dashboard');
    const index = store.index('createdAt');
    
    const now = new Date();
    const cursor = await index.openCursor();
    
    cursor?.onsuccess = (event) => {
      const cursor = (event.target as IDBRequest).result;
      if (cursor) {
        const record = cursor.value;
        if (now > record.metadata.expiresAt) {
          store.delete(record.key);
        }
        cursor.continue();
      }
    };
  }
}
```

### 3. **Smart Storage Manager**

```typescript
// storageManager.ts
import LZString from 'lz-string';

class SmartStorageManager {
  private indexedDBStorage = new DashboardStorage();
  private readonly STORAGE_THRESHOLD = 1024 * 1024; // 1MB

  async storeDashboard(
    cacheKey: string,
    data: IDashboardData,
    libraryId: string,
    viewType: string
  ): Promise<void> {
    const dataSize = this.calculateDataSize(data);
    const useCompression = dataSize > 500 * 1024; // Compress if > 500KB
    const useIndexedDB = dataSize > this.STORAGE_THRESHOLD;

    const metadata: ICacheMetadata = {
      key: cacheKey,
      size: dataSize,
      createdAt: new Date(),
      expiresAt: new Date(Date.now() + 30 * 60 * 1000), // 30 min
      compressed: useCompression,
      viewType: viewType as any,
    };

    if (useIndexedDB) {
      await this.indexedDBStorage.storeDashboardData(
        cacheKey,
        data,
        metadata
      );
    } else {
      // Use localStorage for smaller data
      const storageData = {
        data: useCompression ? this.compressData(data) : data,
        metadata,
      };
      localStorage.setItem(`dashboard_${cacheKey}`, JSON.stringify(storageData));
    }
  }

  async getDashboard(cacheKey: string): Promise<IDashboardData | null> {
    // Try IndexedDB first
    const indexedDBData = await this.indexedDBStorage.getDashboardData(cacheKey);
    if (indexedDBData) return indexedDBData;

    // Fallback to localStorage
    const localData = localStorage.getItem(`dashboard_${cacheKey}`);
    if (!localData) return null;

    try {
      const parsed = JSON.parse(localData);
      
      // Check expiry
      if (new Date() > new Date(parsed.metadata.expiresAt)) {
        localStorage.removeItem(`dashboard_${cacheKey}`);
        return null;
      }

      return parsed.metadata.compressed
        ? this.decompressData(parsed.data)
        : parsed.data;
    } catch {
      localStorage.removeItem(`dashboard_${cacheKey}`);
      return null;
    }
  }

  private calculateDataSize(data: any): number {
    return new Blob([JSON.stringify(data)]).size;
  }

  private compressData(data: any): string {
    return LZString.compress(JSON.stringify(data));
  }

  private decompressData(compressedData: string): any {
    return JSON.parse(LZString.decompress(compressedData));
  }

  async clearExpiredCache(): Promise<void> {
    // Clear expired IndexedDB data
    await this.indexedDBStorage.clearExpiredData();

    // Clear expired localStorage data
    Object.keys(localStorage).forEach(key => {
      if (key.startsWith('dashboard_')) {
        try {
          const data = JSON.parse(localStorage.getItem(key)!);
          if (new Date() > new Date(data.metadata.expiresAt)) {
            localStorage.removeItem(key);
          }
        } catch {
          localStorage.removeItem(key);
        }
      }
    });
  }
}
```

### 4. **Redux Integration**

```typescript
// dashboardSlice.ts
import { createSlice, createAsyncThunk } from '@reduxjs/toolkit';

const storageManager = new SmartStorageManager();

export const fetchDashboardData = createAsyncThunk(
  'dashboard/fetchData',
  async (params: {
    libraryId: string;
    month: string;
    viewType: string;
    filters?: any;
  }) => {
    const cacheKey = `${params.libraryId}_${params.month}_${params.viewType}_${JSON.stringify(params.filters || {})}`;
    
    // Try cache first
    const cachedData = await storageManager.getDashboard(cacheKey);
    if (cachedData) {
      return { data: cachedData, fromCache: true };
    }

    // Fetch from API
    const response = await fetch(`/api/v1/seat-fillers/dashboard?${new URLSearchParams(params)}`);
    const apiData = await response.json();

    // Store in cache
    await storageManager.storeDashboard(
      cacheKey,
      apiData.data,
      params.libraryId,
      params.viewType
    );

    return { data: apiData.data, fromCache: false };
  }
);

const dashboardSlice = createSlice({
  name: 'dashboard',
  initialState: {
    data: null,
    loading: false,
    error: null,
    fromCache: false,
  },
  reducers: {
    clearDashboard: (state) => {
      state.data = null;
    },
  },
  extraReducers: (builder) => {
    builder
      .addCase(fetchDashboardData.pending, (state) => {
        state.loading = true;
        state.error = null;
      })
      .addCase(fetchDashboardData.fulfilled, (state, action) => {
        state.loading = false;
        state.data = action.payload.data;
        state.fromCache = action.payload.fromCache;
      })
      .addCase(fetchDashboardData.rejected, (state, action) => {
        state.loading = false;
        state.error = action.error.message;
      });
  },
});
```

### 5. **React Component Usage**

```typescript
// DashboardComponent.tsx
import React, { useEffect } from 'react';
import { useDispatch, useSelector } from 'react-redux';

const DashboardComponent: React.FC = () => {
  const dispatch = useDispatch();
  const { data, loading, fromCache } = useSelector(state => state.dashboard);

  useEffect(() => {
    dispatch(fetchDashboardData({
      libraryId: 'library123',
      month: '2025-06',
      viewType: 'daily',
    }));
  }, []);

  // Periodic cache cleanup
  useEffect(() => {
    const interval = setInterval(() => {
      storageManager.clearExpiredCache();
    }, 5 * 60 * 1000); // Every 5 minutes

    return () => clearInterval(interval);
  }, []);

  if (loading) return <div>Loading...</div>;

  return (
    <div>
      {fromCache && (
        <div className="cache-indicator">
          📋 Loaded from cache
        </div>
      )}
      {/* Render dashboard */}
    </div>
  );
};
```

## Performance Benefits

### 1. **Storage Comparison**
| Storage Type | Max Size | Speed | Persistence | Use Case |
|--------------|----------|-------|-------------|----------|
| LocalStorage | ~10MB | Fast | Yes | Small data (<1MB) |
| IndexedDB | ~250MB+ | Medium | Yes | Large data (>1MB) |
| Redux State | RAM limit | Fastest | No | Active data only |

### 2. **Compression Results**
- **Original JSON**: ~4MB
- **LZ-String Compressed**: ~800KB-1.2MB (70-80% reduction)
- **IndexedDB + Compression**: ~800KB storage + fast retrieval

### 3. **Cache Strategy**
```typescript
// Intelligent cache invalidation
const shouldRefreshCache = (metadata: ICacheMetadata): boolean => {
  const now = new Date();
  const age = now.getTime() - metadata.createdAt.getTime();
  
  // Different expiry for different view types
  const expiryTimes = {
    daily: 5 * 60 * 1000,    // 5 minutes
    weekly: 15 * 60 * 1000,  // 15 minutes
    monthly: 60 * 60 * 1000, // 1 hour
  };
  
  return age > expiryTimes[metadata.viewType];
};
```

## Installation Requirements

```bash
# Install required packages
npm install lz-string
npm install @types/lz-string --save-dev
```

## Memory Usage Optimization

### 1. **Lazy Loading Seats**
```typescript
// Only load visible seats initially
const VirtualizedSeatGrid: React.FC = () => {
  const [visibleRange, setVisibleRange] = useState({ start: 0, end: 50 });
  
  const visibleSeats = useMemo(() => 
    seatRows.slice(visibleRange.start, visibleRange.end),
    [seatRows, visibleRange]
  );
  
  return (
    <VirtualizedList
      items={visibleSeats}
      onRangeChange={setVisibleRange}
    />
  );
};
```

### 2. **Data Pagination**
```typescript
// Server-side pagination for large datasets
const getPaginatedDashboard = async (page: number, limit: number = 100) => {
  const response = await fetch(
    `/api/v1/seat-fillers/dashboard?page=${page}&limit=${limit}`
  );
  return response.json();
};
```

## Updated Compressed Cell Data Structure

### **Enhanced Cell Data for Offline Operations**

The dashboard now includes additional fields in the compressed cell data structure to support offline operations:

```typescript
// Updated compressed cell data structure
interface ICompressedCellData {
  // Basic fields (existing)
  n?: string; // userName (name)
  p?: string; // userPhone (phone)
  e?: string; // userEmail (email) - NEW
  g: 'male' | 'female' | 'other'; // gender
  m: 'online' | 'offline'; // mode
  s: 'accepted' | 'cancelled' | 'completed' | 'absent' | 'reassigned' | 'pending'; // status
  bs?: 'created' | 'accepted' | 'cancelled' | 'completed' | 'expired' | 'rejected' | 'confirmed'; // bookingStatus
  b?: string; // bookingId
  u?: string; // userId
  d: Date; // bookedAt date
  t?: number; // totalDays
  
  // Additional fields for offline operations (NEW)
  bsd?: string; // bookingStartDate (YYYY-MM-DD)
  bed?: string; // bookingEndDate (YYYY-MM-DD)
  pa?: number; // paymentAmount
  pd?: string; // paymentDate (YYYY-MM-DD)
  bt?: 'daily' | 'weekly' | 'monthly' | 'yearly'; // bookingType
  ps?: 'pending' | 'completed' | 'failed' | 'refunded'; // paymentStatus
}
```

### **Offline Operations Support**

These additional fields enable the following offline operations:

1. **Copy Data Offline**: All necessary booking information is available
2. **Delete SeatFillers**: Use `bookingId` to identify and delete all related seat fillers
3. **Edit SeatFillers**: Use booking data to update both seat fillers and booking records

### **Data Size Impact**

- **Additional fields**: ~200-300 bytes per cell
- **Compression ratio**: Still maintains 70-80% reduction
- **Total payload**: ~1.2-1.5MB (vs original 4MB)

### **Frontend Usage Example**

```typescript
// Example: Extract booking data for offline operations
const extractBookingData = (cellData: ICompressedCellData) => {
  return {
    bookingId: cellData.b,
    userName: cellData.n,
    userEmail: cellData.e,
    userPhone: cellData.p,
    gender: cellData.g,
    bookingType: cellData.bt,
    startDate: cellData.bsd,
    endDate: cellData.bed,
    paymentAmount: cellData.pa,
    paymentDate: cellData.pd,
    paymentStatus: cellData.ps,
    mode: cellData.m,
    status: cellData.s,
  };
};

// Example: Delete all seat fillers for a booking
const deleteBookingSeatFillers = async (bookingId: string) => {
  const response = await fetch(`/api/v1/seat-fillers/booking/${bookingId}`, {
    method: 'DELETE',
  });
  return response.json();
};

// Example: Update booking and seat fillers
const updateBooking = async (bookingId: string, updateData: any) => {
  const response = await fetch(`/api/v1/seat-fillers/booking/${bookingId}`, {
    method: 'PATCH',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(updateData),
  });
  return response.json();
};
```

## Current Implementation Status

### ✅ **Implemented Features**
1. **Compressed Cell Data Structure**: Updated `ICompressedCellData` interface with all new fields
2. **Data Transformation**: Updated `transformCompressedCellData` and `transformToCompressedCellData` functions
3. **Component Updates**: Updated `StudentCell`, `DashboardClient`, `BookingFormModal`, and `StudentSelectionModal` components
4. **Type Safety**: Updated `ICellData` and `StudentBooking` interfaces
5. **Storage Management**: IndexedDB and localStorage implementation with compression
6. **Redux Integration**: Dashboard saga with caching and data transformation

### 🔄 **In Progress**
1. **Cache Key Generation**: Intelligent cache key based on filters and parameters
2. **Compression Ratio Monitoring**: Track compression effectiveness
3. **Error Handling**: Graceful fallbacks for storage failures

### 📋 **Next Steps**
1. **Performance Monitoring**: Add metrics for cache hit rates and load times
2. **Offline Operations**: Implement actual delete and edit functionality
3. **Data Validation**: Add validation for compressed data integrity
4. **User Feedback**: Show cache status and data freshness indicators

This approach will reduce your 4MB payload to ~1.2-1.5MB and provide much faster loading and storage performance while supporting all offline operations. 