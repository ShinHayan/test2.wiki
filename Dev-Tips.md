>  Nvidia드라이버_라이브러리_mismatch오류 해결  

#(2023.07.31)서버가 강제 재부팅 되고 난 후 도커를 재실행 하려 할 때 이런 오류 메시지가 발생  
$ nvidia-smi  
`Failed to initialize NVML: Driver/library version mismatch
`

#해결방법: nvidia procedure 재부팅하면 됨  
$ lsmod | grep nvidia  
순서대로 내려야 함  
$ rmmod nvidia_drm  
$ rmmod nvidia_modeset  
$ rmmod nvidia
