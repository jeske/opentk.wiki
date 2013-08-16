A <a href="http://en.wikipedia.org/wiki/Fragment_(computer_graphics)">Fragment</a> is a candidate to become a pixel in the framebuffer. For every fragment, OpenGL applies a series of tests in order to eliminate the fragment early to avoid updating the framebuffer. 

Most of these tests can be toggled through GL.Enable/Disable, the pages below cover this in more detail. However the most in-depth description of the functionality can only be found in the <a href="http://www.opengl.org/registry/">official OpenGL specification</a>.

The tests are executed from top to bottom, if a fragment did not pass an early test, later tests are ignored. I.e. If the fragment does not pass the Scissor Test, there would be no point in determining whether Depth Test passes or not.

* [[01. Pixel Ownership Test]]
* [[02. Scissor Test]]
* [[03. Multisample Fragment Operations]] (WIP)
* [[04. Stencil Test]]
* [[05. Depth Test]]
* [[06. Occlusion Query]]
* [[07. Blending]]
* [[08. sRGB Conversion]]
* [[09. Dithering]]
* [[10. Logical Operations]]