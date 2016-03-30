Welcome to the dxmanager wiki!

This library is work-in-progress and has atm the ability to create a user-defined window,
initialize the direct3d9 interface and render a frame.

the frame will initially contain a blue background and a triangle consisting of three vertices
with the colors red, green and blue.

as shown in the example project, you first create your win32 window, pass the handle returned by the
CreateWindowEx() function to the DXManager::Init() function. In your message loop you have to call
the render_frame function everytime the loop passes; after the message loop, which will only be reached if an error occured
or the program is going to shutdown you call the DXManager::Free() function to release all resources like the
d3d interface and the d3d device.