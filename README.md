<div align="center">
  <p align="center">
    VKCaptchaSDK — библиотека сервиса VK ID Captcha SDK iOS для защиты приложения от ботов
  </p>
</div>
  
---
  
Подключите VK ID Captcha SDK iOS, чтобы определять, кем является пользователь вашего сервиса: человеком или компьютером.
  
## Требования
 
iOS – 15 и выше.
Swift – 5.9 и выше.
XCode – 16.2 и выше.
Cocopods – 1.13 и выше.
  
  
## Предварительно
  
Подробнее о VK ID Captcha вы можете прочитать в [общем описании сервиса](https://dev.vk.com/ru/vkcaptcha/overview).
  
Подробнее об установке и подключении VK ID Captcha SDK iOS смотрите в [документации](https://dev.vk.com/ru/vkcaptcha/iOS/integration).
  
## Установка

### Swift Package Manager

Добавьте зависимость в `Package.swift`:

```swift
dependencies: [
    .package(url: "https://github.com/VKCOM/vkid-captcha-ios-sdk", .upToNextMajor(from: "1.0.0"))
]
```

Также можно добавить репозиторий через **Add Package Dependencies** в Xcode.

### CocoaPods

Добавьте зависимость в `Podfile`:

```ruby
pod 'VKCaptchaSDK', '~> 1.0', :source => 'https://github.com/VKCOM/vkid-captcha-ios-sdk.git'
```

Затем выполните `pod install --repo-update`.

## Интеграция
  
Для интеграции VK Captcha ID SDK iOS воспользуйтесь [документацией](https://dev.vk.com/ru/vkcaptcha/iOS/integration).
