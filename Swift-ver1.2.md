## SLComposeViewController

### Requirement
```
iOS 6 later
```
```
TARGETS / Build Phases / Link Buinary With Libraries
Social.framework
```
```
import Social
```
### Example
```Swift
class ViewController: UIViewController {
    
    enum shareType: Int {
        case Twitter
        case Facebook
    }

    @IBOutlet weak var bt_twitter: UIButton!
    @IBOutlet weak var bt_facebook: UIButton!
    
    override func viewDidLoad() {
        super.viewDidLoad()
        
        self.bt_twitter.addTarget(self, action: "buttonTap:", forControlEvents: UIControlEvents.TouchUpInside)
        self.bt_facebook.addTarget(self, action: "buttonTap:", forControlEvents: UIControlEvents.TouchUpInside)
        self.bt_twitter.tag = shareType.Twitter.rawValue
        self.bt_facebook.tag = shareType.Facebook.rawValue   
        
    }

    override func didReceiveMemoryWarning() {
        super.didReceiveMemoryWarning()
        // Dispose of any resources that can be recreated.
    }
    
    // MARK: - showSLComposeViewController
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


}
```