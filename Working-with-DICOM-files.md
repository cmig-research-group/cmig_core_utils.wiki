# Writing DICOM files from ctx structures
The prescribed function for writing DICOM files from a ctx structure is `dicomwrite_cmig`:

```
dicomwrite_cmig(ctx_in, output_dir, ref_dcminfo)

>> ctx_in                                                                                                                                                                                                                             
                                                                                                                                                                                                                                      
ctx_in =                                                                                                                                                                                                                              
                                                                                                                                                                                                                                      
  struct with fields:                                                                                                                                                                                                                 
                                                                                                                                                                                                                                      
        imgs: [512x512x32 double]                                                                                                                                                                                                     
    Mvxl2lph: [4x4 double]                                                                                                                                                                                                            
        dimc: 512                                                                                                                                                                                                                     
        dimr: 512                                                                                                                                                                                                                     
        dimd: 32                                                                                                                                                                                                                      
          vx: 0.3906                                                                                                                                                                                                                  
          vy: 0.3906                                                                                                                                                                                                                  
          vz: 3.0000                                                                                                                                                                                                                  
     lphcent: [3x1 double]                                                                                                                                                                                                            
      DirCol: [3x1 double]                                                                                                                                                                                                            
      DirRow: [3x1 double]                                                                                                                                                                                                            
      DirDep: [3x1 double]

>> output_dir                                                                                                                                                                                                                         
                                                                                                                                                                                                                                      
output_dir =                                                                                                                                                                                                                          
                                                                                                                                                                                                                                      
    '/home/ccconlin/Working/refactor/t2_dcms'

>> ref_dcminfo                                                                                                                                                                                                                        
                                                                                                                                                                                                                                      
ref_dcminfo =                                                                                                                                                                                                                         
                                                                                                                                                                                                                                      
  struct with fields:                                                                                                                                                                                                                 
                                                                                                                                                                                                                                      
                                    Filename: '/space/bil-syn01/1/cmig_bil/ccc/rsiapptesting/PDS2053/20230623/Series_5__AX_T2/IMG00001.dcm'                                                                                           
                                 FileModDate: '23-Jan-2025 15:05:46'                                                                                                                                                                  
                                    FileSize: 543412                                                                                                                                                                                  
                                      Format: 'DICOM'                                                                                                                                                                                 
                               FormatVersion: 3                                                                                                                                                                                       
                                       Width: 512                                                                                                                                                                                     
                                      Height: 512                                                                                                                                                                                     
                                    BitDepth: 16                                                                                                                                                                                      
                                   ColorType: 'grayscale'                                                                                                                                                                             
              FileMetaInformationGroupLength: 220                                                                                                                                                                                     
                  FileMetaInformationVersion: [2x1 uint8]                                                                                                                                                                             
                     MediaStorageSOPClassUID: '1.2.840.10008.5.1.4.1.1.4'                                                                                                                                                             
                  MediaStorageSOPInstanceUID: '1.2.840.113619.2.495.11554579.1462079.27083.1685719224.792'                                                                                                                            
                           TransferSyntaxUID: '1.2.840.10008.1.2.1'                                                                                                                                                                   
                      ImplementationClassUID: '1.2.276.0.7230010.3.0.3.6.0'                                                                                                                                                           
                   ImplementationVersionName: 'OFFIS_DCMTK_360'                                                                                                                                                                       
                SourceApplicationEntityTitle: 'MAGICKBOX'                                                                                                                                                                             
                        SpecificCharacterSet: 'ISO_IR 100'                                                                                                                                                                            
                                   ImageType: 'ORIGINAL\PRIMARY\OTHER'                                                                                                                                                                
                                 SOPClassUID: '1.2.840.10008.5.1.4.1.1.4'                                                                                                                                                             
                              SOPInstanceUID: '1.2.840.113619.2.495.11554579.1462079.27083.1685719224.792'                                                                                                                            
                                   StudyDate: '20230623'                                                                                                                                                                              
                                  SeriesDate: '20230623'                                                                                                                                                                              
                             AcquisitionDate: '20230623'                                                                                                                                                                              
--more--
```