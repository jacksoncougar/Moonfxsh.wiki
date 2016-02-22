The RenderState block is 5 bytes long and contains 2 values. The first is a byte representing the D3DRENDERSTATETYPE and the second value is the input for that state (ie, bool, short, int, or float).

    struct RenderState
    {
        _D3DRENDERSTATETYPE type; // byte
        union Value;
        {
            byte[4] bytes;
            short[2] shorts;
            int intValue;
            float floatValue;
        }
    };

    typedef enum _D3DRENDERSTATETYPE {

    // Simple render states that are processed by D3D immediately:

    D3DRS_PS_MIN                        = 0,

    // The following pixel-shader renderstates are all Xbox extensions:

    D3DRS_PSALPHAINPUTS0                = 0,   // Pixel shader, Stage 0 alpha inputs
    D3DRS_PSALPHAINPUTS1                = 1,   // Pixel shader, Stage 1 alpha inputs
    D3DRS_PSALPHAINPUTS2                = 2,   // Pixel shader, Stage 2 alpha inputs
    D3DRS_PSALPHAINPUTS3                = 3,   // Pixel shader, Stage 3 alpha inputs
    D3DRS_PSALPHAINPUTS4                = 4,   // Pixel shader, Stage 4 alpha inputs
    D3DRS_PSALPHAINPUTS5                = 5,   // Pixel shader, Stage 5 alpha inputs
    D3DRS_PSALPHAINPUTS6                = 6,   // Pixel shader, Stage 6 alpha inputs
    D3DRS_PSALPHAINPUTS7                = 7,   // Pixel shader, Stage 7 alpha inputs
    D3DRS_PSFINALCOMBINERINPUTSABCD     = 8,   // Pixel shader, Final combiner inputs ABCD
    D3DRS_PSFINALCOMBINERINPUTSEFG      = 9,   // Pixel shader, Final combiner inputs EFG
    D3DRS_PSCONSTANT0_0                 = 10,  // Pixel shader, C0 in stage 0
    D3DRS_PSCONSTANT0_1                 = 11,  // Pixel shader, C0 in stage 1
    D3DRS_PSCONSTANT0_2                 = 12,  // Pixel shader, C0 in stage 2
    D3DRS_PSCONSTANT0_3                 = 13,  // Pixel shader, C0 in stage 3
    D3DRS_PSCONSTANT0_4                 = 14,  // Pixel shader, C0 in stage 4
    D3DRS_PSCONSTANT0_5                 = 15,  // Pixel shader, C0 in stage 5
    D3DRS_PSCONSTANT0_6                 = 16,  // Pixel shader, C0 in stage 6
    D3DRS_PSCONSTANT0_7                 = 17,  // Pixel shader, C0 in stage 7
    D3DRS_PSCONSTANT1_0                 = 18,  // Pixel shader, C1 in stage 0
    D3DRS_PSCONSTANT1_1                 = 19,  // Pixel shader, C1 in stage 1
    D3DRS_PSCONSTANT1_2                 = 20,  // Pixel shader, C1 in stage 2
    D3DRS_PSCONSTANT1_3                 = 21,  // Pixel shader, C1 in stage 3
    D3DRS_PSCONSTANT1_4                 = 22,  // Pixel shader, C1 in stage 4
    D3DRS_PSCONSTANT1_5                 = 23,  // Pixel shader, C1 in stage 5
    D3DRS_PSCONSTANT1_6                 = 24,  // Pixel shader, C1 in stage 6
    D3DRS_PSCONSTANT1_7                 = 25,  // Pixel shader, C1 in stage 7
    D3DRS_PSALPHAOUTPUTS0               = 26,  // Pixel shader, Stage 0 alpha outputs
    D3DRS_PSALPHAOUTPUTS1               = 27,  // Pixel shader, Stage 1 alpha outputs
    D3DRS_PSALPHAOUTPUTS2               = 28,  // Pixel shader, Stage 2 alpha outputs
    D3DRS_PSALPHAOUTPUTS3               = 29,  // Pixel shader, Stage 3 alpha outputs
    D3DRS_PSALPHAOUTPUTS4               = 30,  // Pixel shader, Stage 4 alpha outputs
    D3DRS_PSALPHAOUTPUTS5               = 31,  // Pixel shader, Stage 5 alpha outputs
    D3DRS_PSALPHAOUTPUTS6               = 32,  // Pixel shader, Stage 6 alpha outputs
    D3DRS_PSALPHAOUTPUTS7               = 33,  // Pixel shader, Stage 7 alpha outputs
    D3DRS_PSRGBINPUTS0                  = 34,  // Pixel shader, Stage 0 RGB inputs
    D3DRS_PSRGBINPUTS1                  = 35,  // Pixel shader, Stage 1 RGB inputs
    D3DRS_PSRGBINPUTS2                  = 36,  // Pixel shader, Stage 2 RGB inputs
    D3DRS_PSRGBINPUTS3                  = 37,  // Pixel shader, Stage 3 RGB inputs
    D3DRS_PSRGBINPUTS4                  = 38,  // Pixel shader, Stage 4 RGB inputs
    D3DRS_PSRGBINPUTS5                  = 39,  // Pixel shader, Stage 5 RGB inputs
    D3DRS_PSRGBINPUTS6                  = 40,  // Pixel shader, Stage 6 RGB inputs
    D3DRS_PSRGBINPUTS7                  = 41,  // Pixel shader, Stage 7 RGB inputs
    D3DRS_PSCOMPAREMODE                 = 42,  // Pixel shader, Compare modes for clipplane texture mode
    D3DRS_PSFINALCOMBINERCONSTANT0      = 43,  // Pixel shader, C0 in final combiner
    D3DRS_PSFINALCOMBINERCONSTANT1      = 44,  // Pixel shader, C1 in final combiner
    D3DRS_PSRGBOUTPUTS0                 = 45,  // Pixel shader, Stage 0 RGB outputs
    D3DRS_PSRGBOUTPUTS1                 = 46,  // Pixel shader, Stage 1 RGB outputs
    D3DRS_PSRGBOUTPUTS2                 = 47,  // Pixel shader, Stage 2 RGB outputs
    D3DRS_PSRGBOUTPUTS3                 = 48,  // Pixel shader, Stage 3 RGB outputs
    D3DRS_PSRGBOUTPUTS4                 = 49,  // Pixel shader, Stage 4 RGB outputs
    D3DRS_PSRGBOUTPUTS5                 = 50,  // Pixel shader, Stage 5 RGB outputs
    D3DRS_PSRGBOUTPUTS6                 = 51,  // Pixel shader, Stage 6 RGB outputs
    D3DRS_PSRGBOUTPUTS7                 = 52,  // Pixel shader, Stage 7 RGB outputs
    D3DRS_PSCOMBINERCOUNT               = 53,  // Pixel shader, Active combiner count (Stages 0-7)
                                               // Pixel shader, Reserved
    D3DRS_PSDOTMAPPING                  = 55,  // Pixel shader, Input mapping for dot product modes
    D3DRS_PSINPUTTEXTURE                = 56,  // Pixel shader, Texture source for some texture modes

    D3DRS_PS_MAX                        = 57,

    D3DRS_ZFUNC                         = 57,  // D3DCMPFUNC
    D3DRS_ALPHAFUNC                     = 58,  // D3DCMPFUNC
    D3DRS_ALPHABLENDENABLE              = 59,  // TRUE to enable alpha blending
    D3DRS_ALPHATESTENABLE               = 60,  // TRUE to enable alpha tests
    D3DRS_ALPHAREF                      = 61,  // BYTE
    D3DRS_SRCBLEND                      = 62,  // D3DBLEND
    D3DRS_DESTBLEND                     = 63,  // D3DBLEND
    D3DRS_ZWRITEENABLE                  = 64,  // TRUE to enable Z writes
    D3DRS_DITHERENABLE                  = 65,  // TRUE to enable dithering
    D3DRS_SHADEMODE                     = 66,  // D3DSHADEMODE
    D3DRS_COLORWRITEENABLE              = 67,  // D3DCOLORWRITEENABLE_ALPHA, etc. per-channel write enable
    D3DRS_STENCILZFAIL                  = 68,  // D3DSTENCILOP to do if stencil test passes and Z test fails
    D3DRS_STENCILPASS                   = 69,  // D3DSTENCILOP to do if both stencil and Z tests pass
    D3DRS_STENCILFUNC                   = 70,  // D3DCMPFUNC
    D3DRS_STENCILREF                    = 71,  // BYTE reference value used in stencil test
    D3DRS_STENCILMASK                   = 72,  // BYTE mask value used in stencil test
    D3DRS_STENCILWRITEMASK              = 73,  // BYTE write mask applied to values written to stencil buffer
    D3DRS_BLENDOP                       = 74,  // D3DBLENDOP setting
    D3DRS_BLENDCOLOR                    = 75,  // D3DCOLOR for D3DBLEND_CONSTANTCOLOR, etc. (Xbox extension)
    D3DRS_SWATHWIDTH                    = 76,  // D3DSWATHWIDTH (Xbox extension)
    D3DRS_POLYGONOFFSETZSLOPESCALE      = 77,  // float Z factor for shadow maps (Xbox extension)
    D3DRS_POLYGONOFFSETZOFFSET          = 78,  // float bias for polygon offset (Xbox extension)
    D3DRS_POINTOFFSETENABLE             = 79,  // TRUE to enable polygon offset for points (Xbox extension)
    D3DRS_WIREFRAMEOFFSETENABLE         = 80,  // TRUE to enable polygon offset for lines (Xbox extension)
    D3DRS_SOLIDOFFSETENABLE             = 81,  // TRUE to enable polygon offset for fills (Xbox extension)
    D3DRS_DEPTHCLIPCONTROL              = 82,  // D3DDCC_CULLPRIMITIVE, etc. (Xbox extension)
    D3DRS_STIPPLEENABLE                 = 83,  // TRUE to enable stipple for polygons (Xbox extension)
    D3DRS_SIMPLE_UNUSED8                = 84,  // Reserved
    D3DRS_SIMPLE_UNUSED7                = 85,  // Reserved
    D3DRS_SIMPLE_UNUSED6                = 86,  // Reserved
    D3DRS_SIMPLE_UNUSED5                = 87,  // Reserved
    D3DRS_SIMPLE_UNUSED4                = 88,  // Reserved
    D3DRS_SIMPLE_UNUSED3                = 89,  // Reserved
    D3DRS_SIMPLE_UNUSED2                = 90,  // Reserved
    D3DRS_SIMPLE_UNUSED1                = 91,  // Reserved

    D3DRS_SIMPLE_MAX                    = 92,

    // State whose handling is deferred until the next Draw[Indexed]Vertices
    // call because of interdependencies on other states:

    D3DRS_FOGENABLE                     = 92,  // TRUE to enable fog blending
    D3DRS_FOGTABLEMODE                  = 93,  // D3DFOGMODE
    D3DRS_FOGSTART                      = 94,  // float fog start (for both vertex and pixel fog)
    D3DRS_FOGEND                        = 95,  // float fog end
    D3DRS_FOGDENSITY                    = 96,  // float fog density
    D3DRS_RANGEFOGENABLE                = 97,  // TRUE to enable range-based fog
    D3DRS_WRAP0                         = 98,  // D3DWRAPCOORD_0, etc. for 1st texture coord.
    D3DRS_WRAP1                         = 99,  // D3DWRAPCOORD_0, etc. for 2nd texture coord.
    D3DRS_WRAP2                         = 100, // D3DWRAPCOORD_0, etc. for 3rd texture coord.
    D3DRS_WRAP3                         = 101, // D3DWRAPCOORD_0, etc. for 4th texture coord.
    D3DRS_LIGHTING                      = 102, // TRUE to enable lighting
    D3DRS_SPECULARENABLE                = 103, // TRUE to enable specular
    D3DRS_LOCALVIEWER                   = 104, // TRUE to enable camera-relative specular highlights
    D3DRS_COLORVERTEX                   = 105, // TRUE to enable per-vertex color
    D3DRS_BACKSPECULARMATERIALSOURCE    = 106, // D3DMATERIALCOLORSOURCE (Xbox extension)
    D3DRS_BACKDIFFUSEMATERIALSOURCE     = 107, // D3DMATERIALCOLORSOURCE (Xbox extension)
    D3DRS_BACKAMBIENTMATERIALSOURCE     = 108, // D3DMATERIALCOLORSOURCE (Xbox extension)
    D3DRS_BACKEMISSIVEMATERIALSOURCE    = 109, // D3DMATERIALCOLORSOURCE (Xbox extension)
    D3DRS_SPECULARMATERIALSOURCE        = 110, // D3DMATERIALCOLORSOURCE
    D3DRS_DIFFUSEMATERIALSOURCE         = 111, // D3DMATERIALCOLORSOURCE
    D3DRS_AMBIENTMATERIALSOURCE         = 112, // D3DMATERIALCOLORSOURCE
    D3DRS_EMISSIVEMATERIALSOURCE        = 113, // D3DMATERIALCOLORSOURCE
    D3DRS_BACKAMBIENT                   = 114, // D3DCOLOR (Xbox extension)
    D3DRS_AMBIENT                       = 115, // D3DCOLOR
    D3DRS_POINTSIZE                     = 116, // float point size
    D3DRS_POINTSIZE_MIN                 = 117, // float point size min threshold
    D3DRS_POINTSPRITEENABLE             = 118, // TRUE to enable point sprites
    D3DRS_POINTSCALEENABLE              = 119, // TRUE to enable point size scaling
    D3DRS_POINTSCALE_A                  = 120, // float point attenuation A value
    D3DRS_POINTSCALE_B                  = 121, // float point attenuation B value
    D3DRS_POINTSCALE_C                  = 122, // float point attenuation C value
    D3DRS_POINTSIZE_MAX                 = 123, // float point size max threshold
    D3DRS_PATCHEDGESTYLE                = 124, // D3DPATCHEDGESTYLE
    D3DRS_PATCHSEGMENTS                 = 125, // DWORD number of segments per edge when drawing patches
    D3DRS_SWAPFILTER                    = 126, // D3DTEXF_LINEAR etc. filter to use for Swap (Xbox extension)
    D3DRS_PRESENTATIONINTERVAL          = 127, // D3DPRESENT_INTERVAL_ONE, etc. (Xbox extension)
    D3DRS_DEFERRED_UNUSED8              = 128, // Reserved
    D3DRS_DEFERRED_UNUSED7              = 129, // Reserved
    D3DRS_DEFERRED_UNUSED6              = 130, // Reserved
    D3DRS_DEFERRED_UNUSED5              = 131, // Reserved
    D3DRS_DEFERRED_UNUSED4              = 132, // Reserved
    D3DRS_DEFERRED_UNUSED3              = 133, // Reserved
    D3DRS_DEFERRED_UNUSED2              = 134, // Reserved
    D3DRS_DEFERRED_UNUSED1              = 135, // Reserved

    D3DRS_DEFERRED_MAX                  = 136,

    // Complex state that has immediate processing:

    D3DRS_PSTEXTUREMODES                = 136, // Pixel shader, Texture addressing modes (Xbox extension)
    D3DRS_VERTEXBLEND                   = 137, // D3DVERTEXBLENDFLAGS
    D3DRS_FOGCOLOR                      = 138, // D3DCOLOR
    D3DRS_FILLMODE                      = 139, // D3DFILLMODE
    D3DRS_BACKFILLMODE                  = 140, // D3DFILLMODE (Xbox extension)
    D3DRS_TWOSIDEDLIGHTING              = 141, // TRUE to enable two-sided lighting (Xbox extension)
    D3DRS_NORMALIZENORMALS              = 142, // TRUE to enable automatic normalization
    D3DRS_ZENABLE                       = 143, // D3DZBUFFERTYPE (or TRUE/FALSE for legacy)
    D3DRS_STENCILENABLE                 = 144, // TRUE to enable stenciling
    D3DRS_STENCILFAIL                   = 145, // D3DSTENCILOP to do if stencil test fails
    D3DRS_FRONTFACE                     = 146, // D3DFRONT (Xbox extension)
    D3DRS_CULLMODE                      = 147, // D3DCULL
    D3DRS_TEXTUREFACTOR                 = 148, // D3DCOLOR used for multi-texture blend
    D3DRS_ZBIAS                         = 149, // LONG Z bias
    D3DRS_LOGICOP                       = 150, // D3DLOGICOP (Xbox extension)
    D3DRS_EDGEANTIALIAS                 = 151, // TRUE to enable edge antialiasing (Xbox extension)
    D3DRS_MULTISAMPLEANTIALIAS          = 152, // TRUE to enable multisample antialiasing
    D3DRS_MULTISAMPLEMASK               = 153, // DWORD per-pixel and per-sample enable/disable
    D3DRS_MULTISAMPLEMODE               = 154, // D3DMULTISAMPLEMODE for the backbuffer (Xbox extension)
    D3DRS_MULTISAMPLERENDERTARGETMODE   = 155, // D3DMULTISAMPLEMODE for non-backbuffer render targets (Xbox extension)
    D3DRS_SHADOWFUNC                    = 156, // D3DCMPFUNC (Xbox extension)
    D3DRS_LINEWIDTH                     = 157, // float (Xbox extension)
    D3DRS_SAMPLEALPHA                   = 158, // D3DSAMPLEALPHA_TOCOVERAGE, etc. (Xbox extension)
    D3DRS_DXT1NOISEENABLE               = 159, // TRUE to enable DXT1 decompression noise (Xbox extension)
    D3DRS_YUVENABLE                     = 160, // TRUE to enable use of D3DFMT_YUY2 and D3DFMT_UYVY texture formats (Xbox extension)
    D3DRS_OCCLUSIONCULLENABLE           = 161, // TRUE to enable Z occlusion culling (Xbox extension)
    D3DRS_STENCILCULLENABLE             = 162, // TRUE to enable stencil culling (Xbox extension)
    D3DRS_ROPZCMPALWAYSREAD             = 163, // TRUE to always read target packet when Z enabled (Xbox extension)
    D3DRS_ROPZREAD                      = 164, // TRUE to always read Z (Xbox extension)
    D3DRS_DONOTCULLUNCOMPRESSED         = 165, // TRUE to never attempt occlusion culling (stencil or Z) on uncompressed packets (Xbox extension)

    D3DRS_MAX                           = 166, // Total number of renderstates

    // Render states that are not supported on Xbox:
    //
    // D3DRS_LINEPATTERN
    // D3DRS_LASTPIXEL
    // D3DRS_CLIPPING
    // D3DRS_FOGVERTEXMODE
    // D3DRS_CLIPPLANEENABLE
    // D3DRS_SOFTWAREVERTEXPROCESSING
    // D3DRS_DEBUGMONITORTOKEN
    // D3DRS_INDEXEDVERTEXBLENDENABLE
    // D3DRS_TWEENFACTOR

    D3DRS_FORCE_DWORD                   = 0x7fffffff, /* force 32-bit size enum */
    } D3DRENDERSTATETYPE;
