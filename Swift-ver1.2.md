# Swift ver1.2

### SLComposeViewController

```Swift
    func showSLComposeViewController(serviceType: String) {
        if let viewController = SLComposeViewController(forServiceType: serviceType) {
            viewController.setInitialText("my message")
            viewController.addURL(NSURL(string: "http://www.apple.com"))
            
            viewController.completionHandler = {(result:SLComposeViewControllerResult) -> Void in
                
                switch result {
                case SLComposeViewControllerResult.Done:
                    
                    switch serviceType {
                    
                    case SLServiceTypeTwitter:
                        println("done post twitter")
                        break
                    case SLServiceTypeFacebook:
                        println("done post facebook")
                        break
                    default:
                        break
                        
                    }
                    
                    break
                    
                case SLComposeViewControllerResult.Cancelled:
                    
                    switch serviceType {
                        
                    case SLServiceTypeTwitter:
                        println("canceled post twitter")
                        break
                    case SLServiceTypeFacebook:
                        println("canceled post facebook")
                        break
                    default:
                        break
                        
                    }
                    
                    break
                default:
                    break
                }
            }
            
            self.presentViewController(viewController, animated: true, completion: nil)
        }
    }

    // MARK: - buttonTap
    func buttonTap (sender: UIButton) {
        
        switch sender.tag {
        case shareType.Twitter.rawValue:
            println("Twitter")
            self.showSLComposeViewController(SLServiceTypeTwitter)
            break
        case shareType.Facebook.rawValue:
            println("Facebook")
            self.showSLComposeViewController(SLServiceTypeFacebook)
            break
        default:
            break
        }
        
    }
```