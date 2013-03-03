Believed to be world data

It's just heightmap + texturing info + some textures
````cpp
typedef struct _SCNKHeader{
  UINT8 FourCC[4];
  UINT32 Version; //?
  UINT32 UncompressedSize;
  UINT32 CompressedSize;
} SCNKHeader, *lpSCNKHeader;
````
 Compression is http://code.google.com/p/lzham/