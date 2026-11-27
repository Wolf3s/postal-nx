cmake_minimum_required(VERSION 3.5)

# Project Name
project(wii_postal)

# Include directories
include_directories(
    .
    RSPiX
    RSPiX/Inc
    RSPiX/Src
    RSPiX/Src/BLUE
    RSPiX/Src/BLUE/unix
    RSPiX/Src/CYAN
    RSPiX/Src/CYAN/Unix
    RSPiX/Src/ORANGE
    RSPiX/Src/ORANGE/CDT
    RSPiX/Src/ORANGE/GameLib
    RSPiX/Src/ORANGE/File
    RSPiX/Src/ORANGE/Multigrid
    RSPiX/Src/GREEN/Image
    WishPiX
    WishPiX/Spry
)

# Source files
set(SOURCE_FILES
    AnimThing.cpp
    ball.cpp
    barrel.cpp
    bouy.cpp
    character.cpp
    chunk.cpp
    deathWad.cpp
    demon.cpp
    dispenser.cpp
    doofus.cpp
    dude.cpp
    explode.cpp
    fire.cpp
    fireball.cpp
    firebomb.cpp
    flag.cpp
    flagbase.cpp
    grenade.cpp
    heatseeker.cpp
    hood.cpp
    item3d.cpp
    mine.cpp
    napalm.cpp
    navnet.cpp
    ostrich.cpp
    person.cpp
    PowerUp.cpp
    pylon.cpp
    rocket.cpp
    sentry.cpp
    SndRelay.cpp
    SoundThing.cpp
    thing.cpp
    Thing3d.cpp
    trigger.cpp
    warp.cpp
    weapon.cpp
    alphablitforpostal.cpp
    Anim3D.cpp
    BufQ.cpp
    bulletFest.cpp
    camera.cpp
    crawler.cpp
    cutscene.cpp
    encrypt.cpp
    gameedit.cpp
    GameSettings.cpp
    grip.cpp
    IdBank.cpp
    InputSettings.cpp
    InputSettingsDlg.cpp
    keys.cpp
    Log.cpp
    logtab.cpp
    MemFileFest.cpp
    MenuSettings.cpp
    MenuTrans.cpp
    net.cpp
    NetBrowse.cpp
    NetClient.cpp
    NetDlg.cpp
    netmsgr.cpp
    NetServer.cpp
    organ.cpp
    Personatorium.cpp
    ProtoBSDIP.cpp
    realm.cpp
    scene.cpp
    score.cpp
    settings.cpp
    smash.cpp
    socket.cpp
    StockPile.cpp
    TexEdit.cpp
    toolbar.cpp
    TriggerRegions.cpp
    update.cpp
    yatime.cpp
    aivars.cpp
    band.cpp
    credits.cpp
    game.cpp
    input.cpp
    localize.cpp
    main.cpp
    menus.cpp
    play.cpp
    SampleMaster.cpp
    title.cpp
    RSPiX/Src/BLUE/unix/Bdebug.cpp
    RSPiX/Src/BLUE/unix/Bjoy.cpp
    RSPiX/Src/BLUE/unix/Bkey.cpp
    RSPiX/Src/BLUE/unix/Bmain.cpp
    RSPiX/Src/BLUE/unix/Bmouse.cpp
    RSPiX/Src/BLUE/unix/Btime.cpp
    RSPiX/Src/BLUE/unix/Bdisp.cpp
    RSPiX/Src/BLUE/unix/Bsound.cpp
    RSPiX/Src/GREEN/Hot/hot.cpp
    RSPiX/Src/GREEN/Image/Image.cpp
    RSPiX/Src/GREEN/Image/Imagecon.cpp
    RSPiX/Src/GREEN/Image/ImageFile.cpp
    RSPiX/Src/GREEN/InputEvent/InputEvent.cpp
    RSPiX/Src/GREEN/Mix/mix.cpp
    RSPiX/Src/GREEN/Mix/MixBuf.cpp
    RSPiX/Src/GREEN/Image/pal.cpp
    RSPiX/Src/GREEN/Image/PalFile.cpp
    RSPiX/Src/GREEN/Sample/sample.cpp
    RSPiX/Src/GREEN/Snd/snd.cpp
    RSPiX/Src/GREEN/SndFx/SndFx.cpp
    RSPiX/Src/GREEN/Task/task.cpp
    RSPiX/Src/GREEN/3D/pipeline.cpp
    RSPiX/Src/GREEN/3D/render.cpp
    RSPiX/Src/GREEN/3D/types3d.cpp
    RSPiX/Src/GREEN/3D/zbuffer.cpp
    RSPiX/Src/GREEN/BLiT/alphablit.cpp
    RSPiX/Src/GREEN/BLiT/BLIT.cpp
    RSPiX/Src/GREEN/BLiT/BLITINIT.cpp
    RSPiX/Src/GREEN/BLiT/BLiTT.cpp
    RSPiX/Src/GREEN/BLiT/CFNT.cpp
    RSPiX/Src/GREEN/BLiT/Fspr1.cpp
    RSPiX/Src/GREEN/BLiT/FSPR8.cpp
    RSPiX/Src/GREEN/BLiT/line.cpp
    RSPiX/Src/GREEN/BLiT/mono.cpp
    RSPiX/Src/GREEN/BLiT/Rotate96.cpp
    RSPiX/Src/GREEN/BLiT/RPrint.cpp
    RSPiX/Src/GREEN/BLiT/ScaleFlat.cpp
    RSPiX/Src/ORANGE/GameLib/ANIMSPRT.cpp
    RSPiX/Src/ORANGE/Attribute/attribute.cpp
    RSPiX/Src/ORANGE/GUI/btn.cpp
    RSPiX/Src/ORANGE/Channel/channel.cpp
    RSPiX/Src/ORANGE/color/colormatch.cpp
    RSPiX/Src/ORANGE/DirtRect/DirtRect.cpp
    RSPiX/Src/ORANGE/color/dithermatch.cpp
    RSPiX/Src/ORANGE/GUI/dlg.cpp
    RSPiX/Src/ORANGE/GUI/edit.cpp
    RSPiX/Src/ORANGE/File/file.cpp
    RSPiX/Src/ORANGE/QuickMath/FixedPoint.cpp
    RSPiX/Src/ORANGE/GUI/guiItem.cpp
    RSPiX/Src/ORANGE/IFF/iff.cpp
    RSPiX/Src/ORANGE/ImageTools/lasso.cpp
    RSPiX/Src/ORANGE/Laymage/laymage.cpp
    RSPiX/Src/ORANGE/GUI/ListBox.cpp
    RSPiX/Src/ORANGE/GUI/ListContents.cpp
    RSPiX/Src/ORANGE/Meter/meter.cpp
    RSPiX/Src/ORANGE/MsgBox/MsgBox.cpp
    RSPiX/Src/ORANGE/GUI/MultiBtn.cpp
    RSPiX/Src/ORANGE/MultiGrid/MultiGrid.cpp
    RSPiX/Src/ORANGE/MultiGrid/MultiGridIndirect.cpp
    RSPiX/Src/ORANGE/GUI/ProcessGui.cpp
    RSPiX/Src/ORANGE/Debug/profile.cpp
    RSPiX/Src/ORANGE/GUI/PushBtn.cpp
    RSPiX/Src/ORANGE/QuickMath/QuickMath.cpp
    RSPiX/Src/ORANGE/GameLib/Region.cpp
    RSPiX/Src/ORANGE/RString/rstring.cpp
    RSPiX/Src/ORANGE/GUI/scrollbar.cpp
    RSPiX/Src/ORANGE/GameLib/SHAPES.cpp
    RSPiX/Src/ORANGE/Parse/SimpleBatch.cpp
    RSPiX/Src/ORANGE/GameLib/SPRITE.cpp
    RSPiX/Src/ORANGE/str/str.cpp
    RSPiX/Src/ORANGE/GUI/txt.cpp
    RSPiX/Src/CYAN/Unix/uDialog.cpp
    RSPiX/Src/CYAN/Unix/uColors.cpp
    RSPiX/Src/CYAN/Unix/uPath.cpp
    WishPiX/Menu/menu.cpp
    WishPiX/Prefs/prefline.cpp
    WishPiX/Prefs/prefs.cpp
    WishPiX/ResourceManager/resmgr.cpp
    WishPiX/Spry/spry.cpp
)


# Add executable
add_executable(${PROJECT_NAME} ${SOURCE_FILES})

# SDL2 Integration
find_package(SDL2 CONFIG REQUIRED)
target_include_directories(${PROJECT_NAME} PRIVATE ${SDL2_INCLUDE_DIRS})
target_link_libraries(${PROJECT_NAME} PRIVATE
    ${SDL2_LIBRARIES}
)

# Compiler options use -O0 -g for debugging 
set(COMMON_COMPILE_FLAGS
    -G0
    -Wall
    -Wextra
    -Wno-narrowing
    -Wno-unused-parameter
    -fno-exceptions
    -fno-rtti
    -fno-strict-aliasing
    -fwrapv
    -DPLATFORM_UNIX
    -DLOCALE=US
    -DTARGET=POSTAL_2015
    -DALLOW_TWINSTICK
)

target_compile_options(${PROJECT_NAME} PRIVATE ${COMMON_COMPILE_FLAGS})

if(NINTENDO_WII)
    ogc_create_dol(${PROJECT_NAME})
	string(TIMESTAMP WII_DATE "%Y%m%d000000")
	configure_file(${CMAKE_CURRENT_SOURCE_DIR}/res/wii/meta.xml.in res/wii/meta.xml @ONLY)
	install(FILES ${CMAKE_CURRENT_BINARY_DIR}/wii_postal.dol
		RENAME boot.dol
		DESTINATION wii_postal COMPONENT wii)
	install(FILES ${CMAKE_CURRENT_SOURCE_DIR}/res/wii/icon.png
		${CMAKE_CURRENT_BINARY_DIR}/res/wii/meta.xml
		DESTINATION wii_postal COMPONENT wii)    
endif()