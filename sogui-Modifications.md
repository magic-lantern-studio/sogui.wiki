This discussion outlines the modifications made to the Github Coin3D _sogui_ git submodule.

## Table of Contents
* [SoGui Modifications](#sogui-modifications)

# **SoGui Modifications**

The following modifications were made to the **sogui** submodule:

  1. Moved _setSeekMode(SbBool enable)_ method in **SoGuiViewer.h.in** from 'protected' to 'public'. This template is used by the SoXt, SoWin, SoQt and SoGtk libraries. 
  2. Moved _isSeekMode()_ method in **SoGuiViewer.h.in** from 'protected' to 'public'. This template is used by the SoXt, SoWin, SoQt and SoGtk libraries.
  3. Moved _setSeekMode(SbBool enable)_ method in **SoGuiExaminerViewer.h.in** from 'protected' to 'public'. This template is used by the SoXt, SoWin, SoQt and SoGtk libraries.
  4. Moved _setSeekMode(SbBool enable)_ method in **SoGuiFlyViewer.h.in** from 'protected' to 'public'. This template is used by the SoXt, SoWin, SoQt and SoGtk libraries.
  5. Moved _setSeekMode(SbBool enable)_ method in **SoGuiPlaneViewer.h.in** from 'protected' to 'public'. This template is used by the SoXt, SoWin, SoQt and SoGtk libraries.
  6. Moved _setSeekMode(SbBool enable)_ method in **SoGuiWalkViewer.h.in** from 'protected' to 'public'. This template is used by the SoXt, SoWin, SoQt and SoGtk libraries.

These modifications are now available in the *magiclantern* branch in the **sogui** Github project. Refer to https://github.com/magic-lantern-studio/sogui/tree/magiclantern for the source code.
