# Rough flow/input-output of the pipelines

## PrefixSum pipeline
input - prefixSumPingBuffer(0)  
output- prefixSumPongBuffer(1)

## RadixSort pipeline
contains 2 pipeline objects
### (i)sortHistPipeline
input(0) - sortKBufferEven, sortKBufferOdd  
output(1)- sortHistBuffer  
### (ii)sortPipeline
descriptor set0 - sortKBufferEven, sortKBufferOdd  
descriptor set1 - sortKBufferOdd, sortKBufferEven  
descriptor set2 - sortKBufferOdd, sortKBufferEven  
descriptor set3 - sortKBufferOdd, sortKBufferEven  
descriptor set4 - sortHistBuffer 

## PreprocessPipeline
input(0) - scene->vertexBuffer, scene->cov3DBuffer  
output(1) - uniformBuffer, vertexAttributeBuffer, tileOverlapBuffer  

