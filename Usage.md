ReleaseRadar is easy to use through the exposed ReleaseRadar class.

```swift
let releaseRadar = ReleaseRadar(iTunesId: "12345678")
releaseRadar.verify { result in
    switch result {
    case .updated(let appInfo):
        // your app has been updated
        // access update information through *appInfo*
    case .notUpdated:
        // no update was performed
    }
}
```