参考程度にお使いください…

[カメラアクセス許可確認](#cameraAuthorization)  
[カメラの初期化（写真）](#photoCameraInit)  
[カメラの初期化（動画）](#videoCameraInit)  
[写真撮影](#takePhoto)  
[動画フレーム取得](#videoFrame)  
[フォトライブラリアクセス許可確認](#photoAuthorization)  
[フォトライブラリ起動](#openPhotoLibrary)  
[フォトライブラリから写真を選択](#selectPhoto)  
[アルバム検索](#searchAlbum)  
[アルバム作成](#createAlbum)  
[ドキュメントに保存されている画像ファイルをアルバムに登録](#savePhotoAlbum)  
[ドキュメントに保存されている画像ファイルをカメラロールに登録](#savePhoto)  

### <a name="cameraAuthorization">カメラアクセス許可確認

```swift
import AVFoundation

fileprivate func cameraAuthorization() {
    let status = AVCaptureDevice.authorizationStatus(forMediaType: AVMediaTypeVideo)
    switch status {
    case .authorized:
        // プライバシー設定でカメラの使用が許可されている
        break
    case .denied:
        // プライバシー設定でカメラの使用が禁止されている
        break
    case .notDetermined:
        // ユーザーがまだ許可選択をしていない
        AVCaptureDevice.requestAccess(forMediaType: AVMediaTypeVideo) { granted in
            if granted {
                DispatchQueue.main.async {
                    // カメラの初期化
                    _ = self.cameraInit()
                }
            } else {
                return
            }
        }
    default:
        break
    }
}
```

### <a name="photoCameraInit">カメラの初期化（写真）

```swift
import AVFoundation

/*
以下の変数が定義されているものとします
fileprivate var captureSession: AVCaptureSession!
fileprivate var captureImageOutput: AnyObject!    // AVCapturePhotoOutput or AVCaptureStillImageOutput
*/

fileprivate func cameraInit() -> Bool {
    // session
    captureSession = AVCaptureSession()
    captureSession.sessionPreset = AVCaptureSessionPresetPhoto

    // capture device
    guard let device = AVCaptureDevice.defaultDevice(withMediaType: AVMediaTypeVideo) else { return false }

    // input
    let videoInput: AVCaptureDeviceInput
    do {
        videoInput = try AVCaptureDeviceInput.init(device: device)
    } catch _ { return false }

    // output
    if #available(iOS 10.0, *) {
        captureImageOutput = AVCapturePhotoOutput()
        if (captureSession.canAddOutput(captureImageOutput as! AVCapturePhotoOutput)) {
            captureSession.addOutput(captureImageOutput as! AVCapturePhotoOutput)
        } else {
            return false
        }
    } else {
        captureImageOutput = AVCaptureStillImageOutput()
        if (captureSession.canAddOutput(captureImageOutput as! AVCaptureStillImageOutput)) {
            captureSession.addOutput(captureImageOutput as! AVCaptureStillImageOutput)
        } else {
            return false
        }
    }
        
    // layer
    guard let videoLayer = AVCaptureVideoPreviewLayer(session: captureSession) else { return false }
    videoLayer.frame = self.view.bounds
    videoLayer.videoGravity = AVLayerVideoGravityResizeAspectFill
    imageView.layer.addSublayer(videoLayer)
        
    if (captureSession.canAddInput(videoInput)) {
        captureSession.addInput(videoInput as AVCaptureDeviceInput)
    } else {
        return false
    }
    self.captureSession.startRunning()
    return true
}

```

### <a name="videoCameraInit">カメラの初期化（動画）

```swift
import AVFoundation

/*
以下の変数が定義されているものとします
fileprivate var captureSession: AVCaptureSession!
fileprivate var captureImageOutput: AVCaptureVideoDataOutput
*/

fileprivate func cameraInit() -> Bool {
    // capture device
    guard let device = AVCaptureDevice.defaultDevice(withMediaType: AVMediaTypeVideo) else { return false }
        
    // フレームレート設定
    do {
        try device.lockForConfiguration()
        device.activeVideoMinFrameDuration = CMTimeMake(1, 30)
        device.unlockForConfiguration()
    } catch _ { return false }
        
    // input
    let videoInput: AVCaptureDeviceInput
    do {
        videoInput = try AVCaptureDeviceInput.init(device: device)
    } catch _ { return false }
        
    // output
    captureImageOutput = AVCaptureVideoDataOutput()
        
    // color channel
    captureImageOutput.videoSettings = [kCVPixelBufferPixelFormatTypeKey as AnyHashable : Int(kCVPixelFormatType_32BGRA)]
        
    // 画像をキャプチャするキューを指定
    let queue = DispatchQueue(label: "myqueue")
    captureImageOutput.setSampleBufferDelegate(self, queue: queue)
        
    // キューがブロックされているときに新しいフレームが来たら削除
    captureImageOutput.alwaysDiscardsLateVideoFrames = true
        
    // セッションの使用準備
    captureSession = AVCaptureSession()
    if (captureSession.canAddInput(videoInput)) {
        captureSession.addInput(videoInput as AVCaptureDeviceInput)
    } else {
        return false
    }
    if (captureSession.canAddOutput(captureImageOutput)) {
        captureSession.addOutput(captureImageOutput)
    } else {
        return false
    }
    captureSession.sessionPreset = AVCaptureSessionPresetHigh
        
    return true
}
```

### <a name="takePhoto">写真撮影

```swift
import AVFoundation

fileprivate func takePhoto() {
    let videoConnection = captureImageOutput.connection(withMediaType: AVMediaTypeVideo)
    if #available(iOS 10.0, *) {
        let capturePhotoSettings = AVCapturePhotoSettings()
        capturePhotoSettings.flashMode = .auto
        capturePhotoSettings.isAutoStillImageStabilizationEnabled = true
        capturePhotoSettings.isHighResolutionPhotoEnabled = false
            
        if let output = captureImageOutput as? AVCapturePhotoOutput {
            output.capturePhoto(with: capturePhotoSettings, delegate: self)
        }
    } else {
        if let output = captureImageOutput as? AVCaptureStillImageOutput {
            output.captureStillImageAsynchronously(from: videoConnection) { (imageDataBuffer, error) in
                if let _ = error { return }
                let imageData = AVCaptureStillImageOutput.jpegStillImageNSDataRepresentation(imageDataBuffer)
                // imageDataをお好きなように
            }
        }
    }
}

@available(iOS 10.0, *)
func capture(_ captureOutput: AVCapturePhotoOutput,
             didFinishProcessingPhotoSampleBuffer photoSampleBuffer: CMSampleBuffer?,
             previewPhotoSampleBuffer: CMSampleBuffer?,
             resolvedSettings: AVCaptureResolvedPhotoSettings,
             bracketSettings: AVCaptureBracketedStillImageSettings?,
             error: Error?) {

   if let photoSampleBuffer = photoSampleBuffer {
        let photoData = AVCapturePhotoOutput.jpegPhotoDataRepresentation(forJPEGSampleBuffer: photoSampleBuffer, previewPhotoSampleBuffer: previewPhotoSampleBuffer)
        // photoDataをお好きなように
    }
}

```

### <a name="videoFrame">動画フレーム取得
```swift
import AVFoundation

extension ViewController: AVCaptureVideoDataOutputSampleBufferDelegate {
    
    internal func captureOutput(_ captureOutput: AVCaptureOutput!, didOutputSampleBuffer sampleBuffer: CMSampleBuffer!, from connection: AVCaptureConnection!) {
        // Sampling Bufferから画像を取得
        guard let imageBuffer = CMSampleBufferGetImageBuffer(sampleBuffer) else { return }
        
        // pixel buffer のベースアドレスをロック
        CVPixelBufferLockBaseAddress(imageBuffer, CVPixelBufferLockFlags(rawValue: CVOptionFlags(0)))
        
        let baseAddress: UnsafeMutableRawPointer = CVPixelBufferGetBaseAddressOfPlane(imageBuffer, 0)!
        
        let bytesPerRow: Int = CVPixelBufferGetBytesPerRow(imageBuffer)
        let width: Int = CVPixelBufferGetWidth(imageBuffer)
        let height: Int = CVPixelBufferGetHeight(imageBuffer)
        
        // 色空間
        let colorSpace: CGColorSpace = CGColorSpaceCreateDeviceRGB()
        let newContext: CGContext = CGContext(data: baseAddress, width: width, height: height, bitsPerComponent: 8, bytesPerRow: bytesPerRow, space: colorSpace, bitmapInfo: CGImageAlphaInfo.premultipliedFirst.rawValue | CGBitmapInfo.byteOrder32Little.rawValue)!
        
        // キャプチャ画像取得
        let imageRef: CGImage = newContext.makeImage()!
        
        // imageRefをお好きなように
    }
    
}
```

### <a name="photoAuthorization">フォトライブラリアクセス許可確認
```swift
import Photos

fileprivate func photoAuthorization() {
    let status = PHPhotoLibrary.authorizationStatus()
    switch status {
    case .authorized:
        // プライバシー設定でフォトライブラリの使用が許可されている
        break
    case .denied:
        // プライバシー設定でフォトライブラリの使用が禁止されている
        break
    case .notDetermined:
        // ユーザーがまだ許可選択をしていない
        PHPhotoLibrary.requestAuthorization() { status in
            if status == APAuthorizationStatus.authorized {
                // フォトライブラリにアクセス
            }
        }
    default:
        break
    }
}
```

### <a name="openPhotoLibrary">フォトライブラリ起動

```swift
#import Photos

fileprivate func openPhotoLibrary() {
    if UIImagePickerController.isSourceTypeAvailable(UIImagePickerControllerSourceType.photoLibrary) {
        let imagePicker = UIImagePickerController()
        imagePicker.delegate = self
        imagePicker.sourceType = UIImagePickerControllerSourceType.photoLibrary
        self.present(imagePicker, animated: true, completion: nil)
    }
}
```

### <a name="selectPhoto">フォトライブラリから写真を選択された

```swift
#import Photos

extension ViewController: UINavigationControllerDelegate {
}

extension ViewController: UIImagePickerControllerDelegate {
    
    func imagePickerController(_ picker: UIImagePickerController, didFinishPickingMediaWithInfo info: [String : Any]) {
        if let image = info[UIImagePickerControllerOriginalImage] as? UIImage {
            if picker.sourceType == .photoLibrary {
               guard let imageURL: URL = info[UIImagePickerControllerReferenceURL] as? URL else { return }
                let fetchResult: PHFetchResult = PHAsset.fetchAssets(withALAssetURLs: [imageURL], options: nil)
                guard let asset: PHAsset = fetchResult.firstObject else { return }
                let manager = PHImageManager.default()
                manager.requestImageData(for: asset, options: nil){
                    (imageData, dataUTI, orientation, info) in
                    if imageData != nil {
                        // imageDataをお好きなように
                        return
                    }
                }
            }
        }
        picker.dismiss(animated: true, completion: nil)
    }
    
}
```

### <a name="searchAlbum">アルバム検索

```swift
#import Photos

fileprivate func searchPhotoAlbum(title: String) -> PHAssetCollection? {
    var assetAlbum: PHAssetCollection?
    let fetchResult = PHAssetCollection.fetchAssetCollection(with: PHAssetCollectionType.album, subtype: PHAssetCollectionSubtype.any, options: nil)

    for i in 0..<fetchResult.count {
        let item = fetchResult.object(at:i)
        if item.localizedTitle == title {
            assetAlbum = item
            break
        }
    }
    return assetAlbum
}
```

### <a name="createAlbum">アルバム作成

```swift
#import Photos

do {
    try PHPhotoLibrary.shared().performChangesAndWait {
        _ = PHAssetCollectionChangeRequest.creationRequestForAssetCollection(withTitle: "album title") 
    }
} catch {
    print("album create error")
}
```

### <a name="savePhotoAlbum">ドキュメントに保存されている画像ファイルをアルバムに登録

```swift
# import Photos

guard let fileURL = FileManager.default.urls(for: .documentDirectory, in: .userDomainMask).first?.appendingPathComponent("temp.png")

do {
    try PHPhotoLibrary.shared().performChangesAndWait {
        let createAssetRequest = PHAssetChangeRequest.creationRequestForAssetFromImage(aFileURL: fileURL)
        guard let assetPlaceholder = createAssetRequest?.placeholderForCreatedAsset else { return }
        guard let albumChangeRequest = PHAssetCollectionChangeRequest(for: album) else { return }
        albumChangeRequest.addAssets([assetPlaceholder] as NSArray)
    }
} catch {
    print("image save error")
}
```

### <a name="savePhoto">ドキュメントに保存されている画像ファイルをカメラロールに登録

```swift
# import Photos

guard let fileURL = FileManager.default.urls(for: .documentDirectory, in: .userDomainMask).first?.appendingPathComponent("temp.png")

PHPhotoLibrary.shared().performChanges(
    { PHAssetChangeRequest.creationRequestForAssetFromImage(atFileURL: fileURL) },
    completionHandler: { (ok, error) in
        let str = ok ? "saved" : "\(error)"
        print(str) 
    })
```
