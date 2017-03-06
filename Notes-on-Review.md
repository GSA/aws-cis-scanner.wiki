Overall, this looks good.
Commented very well.


## First thing to add

- Tests. There are no tests. The original author admits to [this](https://github.com/GSA/aws-cis-scanner/issues/3) but hasn't gotten around to it.

- In that same issue, there's mention of no **error checking**. That's true. When there is an error present, the program just panics which can be a very unpleasant experience. Instead, it should return the error back up. Also, this panicking makes testing really hard. There will be a significant amount of effort to change function signatures and add error handling.

## Nice to haves:
When things are not in compliance, currently does not have the ability to return some information detailing which instance / account is out of compliance. For example, when there is an account that has not rotated credentials within 90 days, it just returns a fail. [Source](https://github.com/GSA/aws-cis-scanner/blob/master/benchmark/iamchecks.go#L398)

## Cleanup - Make it sustainable

- The code uses maps a lot with the keys hardcoded. Those values should be declared as constant variables and then just refer to those variables. 

- Delete [this](https://github.com/GSA/aws-cis-scanner/blob/master/benchmark/iamchecks.go#L11-L12)

- Commented out print lines throughout the code. Seems like leveled logging (e.g. INFO, DEBUG, etc) would be helpful so you don't have to comment out lines like that.

## Some weirdness

- This seems weird [happen](https://github.com/GSA/aws-cis-scanner/blob/master/benchmark/networking.go#L18-L68)

- This function [needs](https://github.com/GSA/aws-cis-scanner/blob/master/benchmark/networking.go#L146) some comments

## more cleanup

- [This](https://github.com/GSA/aws-cis-scanner/blob/master/benchmark/networking.go#L111-L115) could reduced to using [`strings.Join`](https://golang.org/pkg/strings/#Join). (Create a slice of strings then just format it using that function into a single string)

- Uses it own [`regions`](https://github.com/GSA/aws-cis-scanner/blob/master/utility/regions/regions.go) package. Which could lead to being out of sync with the real regions from the SDK. Probably want to use the regions provided in the [SDK](https://github.com/aws/aws-sdk-go/blob/b5d549c8b24bf097dc539a63c4f91e6122740e3a/aws/endpoints/defaults.go)

- These functions [1](https://github.com/GSA/aws-cis-scanner/blob/master/benchmark/monitoring.go#L172) [2](https://github.com/GSA/aws-cis-scanner/blob/master/benchmark/monitoring.go#L188) need comments and error handling. That's because I see that there are errors that occur but are just printed [out](https://github.com/GSA/aws-cis-scanner/blob/master/benchmark/monitoring.go#L180). If the error occurs, more than likely, your check is going to be false. But it'll be false because the error happened.