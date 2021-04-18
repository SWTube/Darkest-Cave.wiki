[Tutorial Link](https://github.com/walbourn/directx-sdk-samples/tree/master/Direct3D11Tutorials)

# Tutorial 2
## `wWinMain`
```cpp
// w prefix -> Unicode Project
    // 2byte system -> w stand for word
int WINAPI wWinMain( _In_ HINSTANCE hInstance, _In_opt_ HINSTANCE hPrevInstance, _In_ LPWSTR lpCmdLine, _In_ int nCmdShow )
{
    ...
    // device == directx device. body of directx
    // FAILED is a WIN32 macro for checking HRESULT
    if( FAILED( InitDevice() ) )
    {
        // clean up devices
        CleanupDevice();
        return 0;
    }
    ...
    // Main message loop
    MSG msg = {0};
    while( WM_QUIT != msg.message )
    {
        // games use peek message, others use get message
            // get -> when there is no event, then wait
            // peek -> runs even though there is no message
        if( PeekMessage( &msg, nullptr, 0, 0, PM_REMOVE ) )
        {
            TranslateMessage( &msg );
            DispatchMessage( &msg );
            // then, msg.message has the message, so check WM_QUIT != msg.message
        }
        ...
    }
    ...
}
```

## `InitWindow`
```cpp
HRESULT InitWindow( HINSTANCE hInstance, int nCmdShow )
{
    ...
    // window handles are used globally in games
    g_hWnd = CreateWindow( L"TutorialWindowClass", L"Direct3D 11 Tutorial 2: Rendering a Triangle",
                           WS_OVERLAPPED | WS_CAPTION | WS_SYSMENU | WS_MINIMIZEBOX,
                           CW_USEDEFAULT, CW_USEDEFAULT, rc.right - rc.left, rc.bottom - rc.top, nullptr, nullptr, hInstance,
                           nullptr );
    ...
}
```

## `InitDevice`
```cpp
HRESULT InitDevice()
{
    ...
    RECT rc;
    // get size of current window (left, top, right, bottom)
    GetClientRect( g_hWnd, &rc );
    ...

    UINT createDeviceFlags = 0;
#ifdef _DEBUG
    // set directx to debug mode
        // check parameter one more time
    createDeviceFlags |= D3D11_CREATE_DEVICE_DEBUG;
#endif

    D3D_DRIVER_TYPE driverTypes[] =
    {
        // 100% GPU
        D3D_DRIVER_TYPE_HARDWARE,
        // no GPU, but CPU is good. SIMD etc
        // faster than WARP
        D3D_DRIVER_TYPE_WARP,
        // 100% software renderer. runs on device without GPU
        D3D_DRIVER_TYPE_REFERENCE,
    };
    UINT numDriverTypes = ARRAYSIZE( driverTypes );

    // the best option would be the first element of feature level
        // if first one is unavailable, then choose next one
        // decision is made by GPU
    // this hardware support feature ~
    // recent GPUs are 12_1 or above
    D3D_FEATURE_LEVEL featureLevels[] =
    {
        D3D_FEATURE_LEVEL_11_1,
        D3D_FEATURE_LEVEL_11_0,
        D3D_FEATURE_LEVEL_10_1,
        D3D_FEATURE_LEVEL_10_0,
    };
	UINT numFeatureLevels = ARRAYSIZE( featureLevels );

    for( UINT driverTypeIndex = 0; driverTypeIndex < numDriverTypes; driverTypeIndex++ )
    {
        g_driverType = driverTypes[driverTypeIndex];
        // create device with the best available feature level
            // g_pd3dDevice: created device
            // g_pd3dDevice's type is ID3D11Device
                // device is body
                // creates / destroys
            // g_pImmediateContext's type is ID3D11DeviceContext
                // context is current flow, state
                // context can be multiple (multithread rendering)
                // differed context -> uses multiple context
                // there is only one main context at the same time
                // changes state / does something
        hr = D3D11CreateDevice( nullptr, g_driverType, nullptr, createDeviceFlags, featureLevels, numFeatureLevels,
                                D3D11_SDK_VERSION, &g_pd3dDevice, &g_featureLevel, &g_pImmediateContext );

        if ( hr == E_INVALIDARG )
        {
            // DirectX 11.0 platforms will not recognize D3D_FEATURE_LEVEL_11_1 so we need to retry without it
            hr = D3D11CreateDevice( nullptr, g_driverType, nullptr, createDeviceFlags, &featureLevels[1], numFeatureLevels - 1,
                                    D3D11_SDK_VERSION, &g_pd3dDevice, &g_featureLevel, &g_pImmediateContext );
        }
        ...
    }
    ...

    // Obtain DXGI factory from device (since we used nullptr for pAdapter above)
    ...

    // Create swap chain
    IDXGIFactory2* dxgiFactory2 = nullptr;
    ...
    if ( dxgiFactory2 )
    {
        // DirectX 11.1 or later
       ...

        // Swap
            // FLIP
                // swap back and front
            // BULLET
                // copy back to front (window mode)
        // struct to create swap chain
        DXGI_SWAP_CHAIN_DESC1 sd = {};
        ...
        // number of buffers
        sd.BufferCount = 1;

        // create swap chain
        hr = dxgiFactory2->CreateSwapChainForHwnd( g_pd3dDevice, g_hWnd, &sd, nullptr, nullptr, &g_pSwapChain1 );
        ...
    }
    else
    {
        // DirectX 11.0 systems
        DXGI_SWAP_CHAIN_DESC sd = {};
        ...

        // create swap chain
        hr = dxgiFactory->CreateSwapChain( g_pd3dDevice, &sd, &g_pSwapChain );
    }

    ...

    // Create a render target view
        // view (in MS): resource exists somewhere. view is an inherited interface. normally read-only
        // render target view: if resources need to be written
        // shader resource view: resources used in shader (textures. read-only)
    ID3D11Texture2D* pBackBuffer = nullptr;
    // creates texture (back buffer)
        // Desktop Window Manager DWM manages front buffer
        // UWP: needs to create back buffer
        // desktop mode: swap chain already has back buffer
    hr = g_pSwapChain->GetBuffer( 0, __uuidof( ID3D11Texture2D ), reinterpret_cast<void**>( &pBackBuffer ) );
    ...

    // RTV
        // resource itself is texture
        // but the type differs by its use using child classes (pointing resource is the same)
        // creation done by device, not context
        // g_pRenderTargetView: ID3D11RenderTargetView
            // buffer to write on screen
            // used to draw on screen by shader + clear buffer explicitly
    hr = g_pd3dDevice->CreateRenderTargetView( pBackBuffer, nullptr, &g_pRenderTargetView );
    // pBackBuffer is a shared pointer. thus decrease reference count (ComPtr)
    pBackBuffer->Release();
    ...

    // Context: draws, clears, changes blending state etc. all about graphics
    // OM: Output Manager
    // sets buffer to draw
        // modern gpu can use up to 8 buffers
        // last parameter: depth buffer
    g_pImmediateContext->OMSetRenderTargets( 1, &g_pRenderTargetView, nullptr );

    // Setup the viewport
        // set the area to draw in back buffer
    D3D11_VIEWPORT vp;
    ...
    // RS: Rasterizer Stage
    g_pImmediateContext->RSSetViewports( 1, &vp );
    // now buffer is set, region to draw in buffer is set

    // D3D11 mandates shader
        // shader debugging / compilation is different
    // Compile the vertex shader
    ID3DBlob* pVSBlob = nullptr;
        // entry point: vertex shader
        // shader model: vs 4.0
    // this is global function -> user defined helper function
    // blob now has compiled binary data
    hr = CompileShaderFromFile( L"Tutorial02.fxh", "VS", "vs_4_0", &pVSBlob );
    // shader compilation can fail often (human error)
    if( FAILED( hr ) )
    {
        MessageBox( nullptr,
                    L"The FX file cannot be compiled.  Please run this executable from the directory that contains the FX file.", L"Error", MB_OK );
        return hr;
    }

	// Create the vertex shader
	hr = g_pd3dDevice->CreateVertexShader( pVSBlob->GetBufferPointer(), pVSBlob->GetBufferSize(), nullptr, &g_pVertexShader );
  // can fail if shader is OK, but GPU can't support the shader model
	if( FAILED( hr ) )
	{	
		pVSBlob->Release();
        return hr;
	}

    // Define the input layout
        // data of vertex to send to GPU
        // "POSITION" is a D3D semantic
            // https://docs.microsoft.com/en-us/windows/win32/direct3dhlsl/dx-graphics-hlsl-semantics
    D3D11_INPUT_ELEMENT_DESC layout[] =
    {
        { "POSITION", 0, DXGI_FORMAT_R32G32B32_FLOAT, 0, 0, D3D11_INPUT_PER_VERTEX_DATA, 0 },
    };
	UINT numElements = ARRAYSIZE( layout );

    // Create the input layout
    hr = g_pd3dDevice->CreateInputLayout( layout, numElements, pVSBlob->GetBufferPointer(),
                                          pVSBlob->GetBufferSize(), &g_pVertexLayout );
    ...

    // Set the input layout to current context (curent rendering state)
        // IA: Input Assembly
    g_pImmediateContext->IASetInputLayout( g_pVertexLayout );

    // Compile the pixel shader
    ID3DBlob* pPSBlob = nullptr;
    hr = CompileShaderFromFile( L"Tutorial02.fxh", "PS", "ps_4_0", &pPSBlob );
    ...

    // Create the pixel shader
    hr = g_pd3dDevice->CreatePixelShader( pPSBlob->GetBufferPointer(), pPSBlob->GetBufferSize(), nullptr, &g_pPixelShader );
    ...

    // Create vertex buffer
        // in modern 3d graphics, normalized device coordinate is used
        // x (width) y (height) z (depth)
            // [-1.0, 1.0] for x, y
            // [ 0.0, 1.0] for z
        // this NDC is the final format to be used by DirectX
    SimpleVertex vertices[] =
    {
        XMFLOAT3( 0.0f, 0.5f, 0.5f ),
        XMFLOAT3( 0.5f, -0.5f, 0.5f ),
        XMFLOAT3( -0.5f, -0.5f, 0.5f ),
    };
    // create vertex buffer by using D3D11_BUFFER_DESC
    D3D11_BUFFER_DESC bd = {};
    // D3D11_USAGE
        // D3D11_USAGE_DEFAULT
            // resource resides in GPU
        // D3D11_USAGE_IMMUTABLE
            // doesn't change the data created
        // D3D11_USAGE_DYNAMIC
            // uses lock everytime used
            // resource can be stored elsewhere
                // normally stored by system then sent to GPU
        // D3D11_USAGE_STAGING
            // this is not / never GPU memory
            // if we want to copy the resource from GPU (e.a. front buffer) to the system
                  // create a texture by D3D11_USAGE_STAGING, then copy the resource from GPU
    bd.Usage = D3D11_USAGE_DEFAULT;
    bd.ByteWidth = sizeof( SimpleVertex ) * 3;
    // what kind of buffer?
    // D3D11_BIND_FLAG
        // D3D11_BIND_VERTEX_BUFFER
        ...
        // D3D11_BIND_SHADER_RESOURCE
            // texture
        D3D11_BIND_STREAM_OUTPUT
            // specify a vertex buffer, then write the result to a memory, not sending them to the pixel shader
        ...
        // D3D11_BIND_UNORDERED_ACCESS
            // Computed shader
    bd.BindFlags = D3D11_BIND_VERTEX_BUFFER;
    bd.CPUAccessFlags = 0;

    // D3D11_SUBRESOURCE_DATA is used by textures too
    D3D11_SUBRESOURCE_DATA InitData = {};
    InitData.pSysMem = vertices;
    hr = g_pd3dDevice->CreateBuffer( &bd, &InitData, &g_pVertexBuffer );
    ...

    // Set vertex buffer
    UINT stride = sizeof( SimpleVertex );
    UINT offset = 0; 
    g_pImmediateContext->IASetVertexBuffers( 0, 1, &g_pVertexBuffer, &stride, &offset );

    // Set primitive topology
    g_pImmediateContext->IASetPrimitiveTopology( D3D11_PRIMITIVE_TOPOLOGY_TRIANGLELIST );

    return S_OK;
}
```

## `CompileShaderFromFile`
```cpp
HRESULT CompileShaderFromFile( const WCHAR* szFileName, LPCSTR szEntryPoint, LPCSTR szShaderModel, ID3DBlob** ppBlobOut )
{
    HRESULT hr = S_OK;

    DWORD dwShaderFlags = D3DCOMPILE_ENABLE_STRICTNESS;
#ifdef _DEBUG
    // Set the D3DCOMPILE_DEBUG flag to embed debug information in the shaders.
    // Setting this flag improves the shader debugging experience, but still allows 
    // the shaders to be optimized and to run exactly the way they will run in 
    // the release configuration of this program.
    // this flag slows the program. only used for shader debugging
    // (shader debug is done as the last resort)
    dwShaderFlags |= D3DCOMPILE_DEBUG;

    // Disable optimizations to further improve shader debugging
    dwShaderFlags |= D3DCOMPILE_SKIP_OPTIMIZATION;
#endif

    // Blob: text data (almost only used in shaders)
        // binary large object
    ID3DBlob* pErrorBlob = nullptr;
    // ppBlobOut will now have the compiled shader code
    // compile is done outside, binary data is retrieved
        // if compiler is already compiled, then use it directly
        // we can send pDefines (second parameter) for conditional macro to control the compilation
        // normally uses shader cache
            // compare the cache, if there is a change, update the cache
    hr = D3DCompileFromFile( szFileName, nullptr, nullptr, szEntryPoint, szShaderModel, 
        dwShaderFlags, 0, ppBlobOut, &pErrorBlob );
    ...

    return S_OK;
}
```

## Shaders
```fxh
float4 VS( float4 Pos : POSITION ) : SV_POSITION
{
    return Pos;
}

// colors fragment
float4 PS( float4 Pos : SV_POSITION ) : SV_Target
{
    return float4( 1.0f, 1.0f, 0.0f, 1.0f );    // Yellow, with Alpha = 1
}
```

## `Render`
```cpp
void Render()
{
    // Clear the back buffer
        // normally, color is composed of 4 float elements (RGBA)
        // render target view is back buffer (points at the texture of the swap chain)
    g_pImmediateContext->ClearRenderTargetView( g_pRenderTargetView, Colors::MidnightBlue );

    // Render a triangle
        // layout settings / topology / vertex buffer normally are in rendering (it might change)
    g_pImmediateContext->VSSetShader( g_pVertexShader, nullptr, 0 );
    g_pImmediateContext->PSSetShader( g_pPixelShader, nullptr, 0 );
    // Use DrawIndexed more often
    g_pImmediateContext->Draw( 3, 0 );

    // Present the information rendered to the back buffer to the front buffer (the screen)
        // the exact time swap happens is unknown. it is defined by the GPU drivers
        // occurs in async method
    g_pSwapChain->Present( 0, 0 );
}
```

## `WndProc`
```cpp
// callback function
LRESULT CALLBACK WndProc( HWND hWnd, UINT message, WPARAM wParam, LPARAM lParam )
{
    ...
    switch( message )
    {
    ...
    case WM_DESTROY:
        // sends WM_QUIT
        PostQuitMessage( 0 );
        break;

        // Note that this tutorial does not handle resizing (WM_SIZE) requests,
        // so we created the window without the resize border.
    ...
    }

    return 0;
}
```

## `CleanupDevice()`
```cpp
void CleanupDevice()
{
    if( g_pImmediateContext ) g_pImmediateContext->ClearState();

    if( g_pVertexBuffer ) g_pVertexBuffer->Release();
    if( g_pVertexLayout ) g_pVertexLayout->Release();
    if( g_pVertexShader ) g_pVertexShader->Release();
    if( g_pPixelShader ) g_pPixelShader->Release();
    if( g_pRenderTargetView ) g_pRenderTargetView->Release();
    if( g_pSwapChain1 ) g_pSwapChain1->Release();
    if( g_pSwapChain ) g_pSwapChain->Release();
    if( g_pImmediateContext1 ) g_pImmediateContext1->Release();
    if( g_pImmediateContext ) g_pImmediateContext->Release();
    if( g_pd3dDevice1 ) g_pd3dDevice1->Release();
    if( g_pd3dDevice ) g_pd3dDevice->Release();
}
```

# Tutorial 3
## Global Variables
```cpp
...
// constant buffer
ID3D11Buffer*           g_pConstantBuffer = nullptr;
// no need to use XMMATRIX
// needs to be 4 x 4 matrix
XMMATRIX                g_World;
XMMATRIX                g_View;
XMMATRIX                g_Projection;
```

## `InitDevice`
```cpp
HRESULT InitDevice()
{
    ...
    // Define the input layout
    D3D11_INPUT_ELEMENT_DESC layout[] =
    {
        { "POSITION", 0, DXGI_FORMAT_R32G32B32_FLOAT, 0, 0, D3D11_INPUT_PER_VERTEX_DATA, 0 },
        { "COLOR", 0, DXGI_FORMAT_R32G32B32A32_FLOAT, 0, 12, D3D11_INPUT_PER_VERTEX_DATA, 0 },
    };
    UINT numElements = ARRAYSIZE( layout );

    // Create the input layout
    hr = g_pd3dDevice->CreateInputLayout( layout, numElements, pVSBlob->GetBufferPointer(),
                                          pVSBlob->GetBufferSize(), &g_pVertexLayout );
    pVSBlob->Release();
    if( FAILED( hr ) )
        return hr;

    // Set the input layout
    g_pImmediateContext->IASetInputLayout( g_pVertexLayout );
    ...
    
    // Create vertex buffer
        // this is not NDC. this is real coordinate.
        // real coordinate will differ by position of camera
    SimpleVertex vertices[] =
    {
        { XMFLOAT3( -1.0f, 1.0f, -1.0f ), XMFLOAT4( 0.0f, 0.0f, 1.0f, 1.0f ) },
        { XMFLOAT3( 1.0f, 1.0f, -1.0f ), XMFLOAT4( 0.0f, 1.0f, 0.0f, 1.0f ) },
        { XMFLOAT3( 1.0f, 1.0f, 1.0f ), XMFLOAT4( 0.0f, 1.0f, 1.0f, 1.0f ) },
        { XMFLOAT3( -1.0f, 1.0f, 1.0f ), XMFLOAT4( 1.0f, 0.0f, 0.0f, 1.0f ) },
        { XMFLOAT3( -1.0f, -1.0f, -1.0f ), XMFLOAT4( 1.0f, 0.0f, 1.0f, 1.0f ) },
        { XMFLOAT3( 1.0f, -1.0f, -1.0f ), XMFLOAT4( 1.0f, 1.0f, 0.0f, 1.0f ) },
        { XMFLOAT3( 1.0f, -1.0f, 1.0f ), XMFLOAT4( 1.0f, 1.0f, 1.0f, 1.0f ) },
        { XMFLOAT3( -1.0f, -1.0f, 1.0f ), XMFLOAT4( 0.0f, 0.0f, 0.0f, 1.0f ) },
    };
    ...
    // Create index buffer
    WORD indices[] =
    {
        3,1,0,
        2,1,3,

        0,5,4,
        1,5,0,

        3,4,7,
        0,4,3,

        1,6,5,
        2,6,1,

        2,7,6,
        3,7,2,

        6,4,5,
        7,4,6,
    };
    ...
    bd.ByteWidth = sizeof( WORD ) * 36;        // 36 vertices needed for 12 triangles in a triangle list
    bd.BindFlags = D3D11_BIND_INDEX_BUFFER;
    ...
    // Set index buffer
        // 16 bit unsigned integer
        // if 32 bit, then DWORD instead of WORD
    g_pImmediateContext->IASetIndexBuffer( g_pIndexBuffer, DXGI_FORMAT_R16_UINT, 0 );
    ...
    // Create the constant buffer
        // read-only parameter sent to shader
        // must be 16 bit aligned
    bd.Usage = D3D11_USAGE_DEFAULT;
    bd.ByteWidth = sizeof(ConstantBuffer);
    bd.BindFlags = D3D11_BIND_CONSTANT_BUFFER;
    bd.CPUAccessFlags = 0;
    hr = g_pd3dDevice->CreateBuffer( &bd, nullptr, &g_pConstantBuffer );
    ...

    // Initialize the world matrix
    g_World = XMMatrixIdentity();

    // Initialize the view matrix
        // camera
    // position of eye
    XMVECTOR Eye = XMVectorSet( 0.0f, 1.0f, -5.0f, 0.0f );
    // where the camera facing
    XMVECTOR At = XMVectorSet( 0.0f, 1.0f, 0.0f, 0.0f );
    // the position where the camera's head is pointing
    XMVECTOR Up = XMVectorSet( 0.0f, 1.0f, 0.0f, 0.0f );
    g_View = XMMatrixLookAtLH( Eye, At, Up );

    // Initialize the projection matrix
        // 1. provides / removes perspective
        // 2. normalizes coordinates
    g_Projection = XMMatrixPerspectiveFovLH( XM_PIDIV2, width / (FLOAT)height, 0.01f, 100.0f );

    return S_OK;
}
```

## Shader
```hlsl
//--------------------------------------------------------------------------------------
// Constant Buffer Variables
//--------------------------------------------------------------------------------------
    // b0 ~ b7. slot number
    // memory structure must be the same as the one defined in the application
cbuffer ConstantBuffer : register( b0 )
{
    // matrix: 4x4. 64 byte
    matrix World;
    matrix View;
    matrix Projection;
}

//--------------------------------------------------------------------------------------
struct VS_OUTPUT
{
    float4 Pos : SV_POSITION;
    float4 Color : COLOR0;
};

//--------------------------------------------------------------------------------------
// Vertex Shader
//--------------------------------------------------------------------------------------
VS_OUTPUT VS( float4 Pos : POSITION, float4 Color : COLOR )
{
    VS_OUTPUT output = (VS_OUTPUT)0;
    // if World is not transposed, mul is impossible
    output.Pos = mul( Pos, World );
    // translation of above statement:
        // output.Pos.x = dot(Pos.xyzw, World._m00_m01_m02_m03);
        // output.Pos.y = dot(Pos.xyzw, World._m10_m11_m12_m13);
        // output.Pos.z = dot(Pos.xyzw, World._m20_m21_m22_m23);
        // output.Pos.w = dot(Pos.xyzw, World._m30_m31_m32_m33);
        // dot must be implemented by GPU
    output.Pos = mul( output.Pos, View );
    output.Pos = mul( output.Pos, Projection );
    output.Color = Color;
    return output;
}


//--------------------------------------------------------------------------------------
// Pixel Shader
//--------------------------------------------------------------------------------------
float4 PS( VS_OUTPUT input ) : SV_Target
{
    return input.Color;
}
```

## `Render`
```cpp
void Render()
{
    // Update our time
    static float t = 0.0f;
    
    // check GPU
    if( g_driverType == D3D_DRIVER_TYPE_REFERENCE )
    {
        t += ( float )XM_PI * 0.0125f;
    }
    else
    {
        static ULONGLONG timeStart = 0;
        ULONGLONG timeCur = GetTickCount64();
        if( timeStart == 0 )
            timeStart = timeCur;
        t = ( timeCur - timeStart ) / 1000.0f;
    }

    //
    // Animate the cube
    //
    g_World = XMMatrixRotationY( t );

    //
    // Clear the back buffer
    //
    g_pImmediateContext->ClearRenderTargetView( g_pRenderTargetView, Colors::MidnightBlue );

    //
    // Update variables
    //
    ConstantBuffer cb;
    // why transpose?
        // recent CPUs are SIMD. single instruction multiple data
        // GPUs follow SIMD.
        // if B = A * M where A is 1x2 vector and M is 2x2 matrix,
        // A = (x, y)
        // M = (m00, m01
        //      m10, m11)
        // B.x = A.x * m00 + A.y * m10
        // B.y = A.x * m01 + A.y * m11
        // according to SIMD, operation above consumes too much computation
        // so transpose M
        // M_T = (m00, m10
        //        m01, m11)
        // now, x and y can be multiplied to m00 and m10 at the same time
            // x * m00 + y * m10
            // GPU and CPU supports this (dot production)
    cb.mWorld = XMMatrixTranspose( g_World );
    cb.mView = XMMatrixTranspose( g_View );
    cb.mProjection = XMMatrixTranspose( g_Projection );
    // in DX12, you can't change the state easily unlike in DX11
    g_pImmediateContext->UpdateSubresource( g_pConstantBuffer, 0, nullptr, &cb, 0, 0 );

    //
    // Renders a triangle
    //
    g_pImmediateContext->VSSetShader( g_pVertexShader, nullptr, 0 );
    g_pImmediateContext->VSSetConstantBuffers( 0, 1, &g_pConstantBuffer );
    g_pImmediateContext->PSSetShader( g_pPixelShader, nullptr, 0 );
    g_pImmediateContext->DrawIndexed( 36, 0, 0 );        // 36 vertices needed for 12 triangles in a triangle list

    //
    // Present our back buffer to our front buffer
    //
    g_pSwapChain->Present( 0, 0 );
}
```