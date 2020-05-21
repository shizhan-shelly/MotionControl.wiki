# 细节描述

QGLWidget类专门用于渲染OpenGL图形。
QGLWidget提供了若干显示OpenGL图形的功能，并将其集成到QT的应用程序中。方便开发者使用。你可以继承该类，使用这些子类，就像QWidget一样。
QGLWidget provides three convenient virtual functions that you can reimplement in your subclass to perform the typical OpenGL tasks:

paintGL() - Renders the OpenGL scene. Gets called whenever the widget needs to be updated.
resizeGL() - Sets up the OpenGL viewport, projection, etc. Gets called whenever the widget has been resized (and also when it is shown for the first time because all newly created widgets get a resize event automatically).
initializeGL() - Sets up the OpenGL rendering context, defines display lists, etc. Gets called once before the first time resizeGL() or paintGL() is called.