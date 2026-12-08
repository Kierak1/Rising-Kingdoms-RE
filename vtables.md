# VTables

## CHPFSFile (Pak/Archive Object)
Base: `0x7DDDFC`
| Offset | Address    | Name                                  |
|--------|------------|---------------------------------------|
| +0     | 0x006AE700 | CHPFSFile_GetTypeName                |
| +4     | 0x006AE710 | CHPFSFile_DynamicCast                |
| +8     | 0x006AE850 | CHPFSFile_scalar_deleting_destructor |
| +12    | 0x006AE920 | CHPFSFile_OpenFileStream             |
| +16    | 0x006AEB90 | CHPFSFile_Exists                     |

## CHPFile (Stream Object)
Base: `0x7DF0A0`
| Offset | Address    | Name                                |
|--------|------------|-------------------------------------|
| +0     | 0x006C2730 | CHPFile_GetTypeName                |
| +4     | 0x006C2740 | CHPFile_DynamicCast                |
| +8     | 0x006C0980 | CHPFile_scalar_deleting_destructor |
| +12    | 0x006C2800 | CHPFile_Read                       |
| +16    | 0x006A6AF0 | CHPFile_ReadAt                     |
| +20    | 0x006C28B0 | CHPFile_Write                      |
| +24    | 0x006A6B20 | CHPFile_WriteAt                    |
| +28    | 0x006C2970 | CHPFile_Seek                       |

## CVFSNode_HPFS (Storage Backend)
Base: `0x7DEFA0`
| Offset | Address    | Name                               |
|--------|------------|------------------------------------|
| +0     | (inherited)| CVFSNode_Base methods              |

## CVFSNode_Base (Abstract Storage)
Base: `0x7DF038`
| Offset | Address    | Name                               |
|--------|------------|------------------------------------|
| +0     | (varies)   | GetTypeName                        |
| +4     | (varies)   | Alloc                              |
| +8     | (varies)   | Realloc                            |
| +12    | (varies)   | Free                               |
| +16    | (varies)   | Lock                               |
| +20    | (varies)   | Unlock                             |
| +32    | (varies)   | GetSize                            |
| +36    | (varies)   | Read                               |
| +40    | (varies)   | Write                              |
| +44    | (varies)   | GetLastError                       |
| +48    | (varies)   | Flush                              |
| +52    | (varies)   | Close                              |
