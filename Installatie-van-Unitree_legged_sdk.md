De uitvoering van de standaard beschreven uitleg te [Unitree tros documentatie](https://docs.trossenrobotics.com/unitree_go1_docs/getting_started/legged_sdk.html)
heeft enkele beperkingen tot een uitvoerbare versie. Ten eerste zal een extra dependency moeten worden toegevoegd. Ten tweede zal de CMakeLists.txt file moeten worden aangepast.

Volgende stappen zijn uitgevoerd voor het integreren van legged_sdk:
1. sudo apt-get install git
2. sudo apt update && sudo apt install build-essential g++ libglib2.0-dev cmake
3. git clone https://github.com/lcm-proj/lcm.git
4. cd lcm
5. mkdir build
6. cd build
7. cmake ..
8. make
9. sudo make install
10. sudo apt-get install python-dev && sudo apt-get install python3-dev
11. cd ..
12. cd lcm-python
13. sudo python3 setup.py install

vervolgens kunnen wij een directory opstellen voor de Unitree_legged_sdk, zoals beschreven in de trossenrobotics link:
1. cd ~
2. sudo apt-get install libboost-all-dev
3. git clone -b v3.8.0 https://github.com/unitreerobotics/unitree_legged_sdk.git
3. cd unitree_legged_sdk

pas de CMake file aan om een target_link_libraries verwijzing te hebben per executable voorbeeld:
```
cmake_minimum_required(VERSION 2.8.3) 
project(unitree_legged_sdk) 
  
include_directories(include) 
  
link_directories(lib) 
  
add_compile_options(-std=c++11) 
  
set(EXTRA_LIBS -pthread libunitree_legged_sdk_amd64.so lcm) 
  
set(CMAKE_CXX_FLAGS "-O3 -fPIC") 
  
# one pc one process 
add_executable(example_position examples/example_position.cpp) 
target_link_libraries(example_position ${EXTRA_LIBS}) 
  
add_executable(example_velocity examples/example_velocity.cpp) 
target_link_libraries(example_velocity ${EXTRA_LIBS}) 
  
add_executable(example_torque examples/example_torque.cpp) 
target_link_libraries(example_torque ${EXTRA_LIBS}) 
  
add_executable(example_walk examples/example_walk.cpp) 
target_link_libraries(example_walk ${EXTRA_LIBS}) 
  
add_executable(example_wirelessHandle examples/example_wirelessHandle.cpp) 
target_link_libraries(example_wirelessHandle ${EXTRA_LIBS}) 
  
# multi pc 
add_executable(udp_send_test examples/multi_pc_udp_send.cpp) 
target_link_libraries(udp_send_test ${EXTRA_LIBS}) 
  
add_executable(udp_recv_test examples/multi_pc_udp_recv.cpp) 
target_link_libraries(udp_recv_test ${EXTRA_LIBS}) 
  
# lcm server 
add_executable(lcm_server examples/lcm_server.cpp) 
target_link_libraries(lcm_server ${EXTRA_LIBS}) 
```
voer vervolgens het volgend commandos uit:
4. mkdir build
5. cd build
6. cmake ..
7. make

indien er geen foutmeldingen ontstaan zou het programma correct moeten zijn geïntegreerd.
