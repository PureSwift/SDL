# SDL 3 only: the SDL 1 and 2 modules stay SwiftPM's.

sdl3swift_add_c_module(CSDL3 sdl3)

sdl3swift_add_library(SDL3Swift SDL3)
target_link_libraries(SDL3Swift PUBLIC CSDL3)

if(SDL3SWIFT_BUILD_IMAGE)
  sdl3swift_add_c_module(CSDL3Image sdl3-image)
  sdl3swift_add_library(SDL3Image SDL3Image)
  target_link_libraries(SDL3Image PUBLIC SDL3Swift CSDL3Image)
endif()

if(SDL3SWIFT_BUILD_MIXER)
  sdl3swift_add_c_module(CSDL3Mixer sdl3-mixer)
  sdl3swift_add_library(SDL3Mixer SDL3Mixer)
  target_link_libraries(SDL3Mixer PUBLIC SDL3Swift CSDL3Mixer)
endif()

if(SDL3SWIFT_BUILD_TTF)
  sdl3swift_add_c_module(CSDL3TTF sdl3-ttf)
endif()
