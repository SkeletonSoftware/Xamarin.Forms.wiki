http://jonathanpeppers.com/Blog/build-xamarin-forms-from-source
https://learn.microsoft.com/en-us/xamarin/cross-platform/app-fundamentals/nuget-manual
https://devblogs.microsoft.com/xamarin/debugging-xamarin-forms/

.\nuget.exe pack Xamarin.Forms.SkeletonSoftware.nuspec -properties configuration=release

.\nuget.exe push -Source "SkeletonXamarinForms" -ApiKey az C:\WORK\repos\JobkaMobile\Xamarin.Forms.Skeleton.5.0.0.2623-internally-fixed.nupkg