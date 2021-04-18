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
    IDXGIFactory1* dxgiFactory = nullptr;
    {
        IDXGIDevice* dxgiDevice = nullptr;
        hr = g_pd3dDevice->QueryInterface( __uuidof(IDXGIDevice), reinterpret_cast<void**>(&dxgiDevice) );
        if (SUCCEEDED(hr))
        {
            IDXGIAdapter* adapter = nullptr;
            hr = dxgiDevice->GetAdapter(&adapter);
            if (SUCCEEDED(hr))
            {
                hr = adapter->GetParent( __uuidof(IDXGIFactory1), reinterpret_cast<void**>(&dxgiFactory) );
                adapter->Release();
            }
            dxgiDevice->Release();
        }
    }
    if (FAILED(hr))
        return hr;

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
    g_pSwapChain->Present( 0, 0 );
}
```