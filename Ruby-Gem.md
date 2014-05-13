If you want a ruby gem version installed on your machine then you can use [Bundler](http://bundler.io/) or Gem(http://rubygems.org/) to install GitVersion

	gem install GitVersion

The calling conventions and the output are the same as the command line version.	

### Example
This is from the build script of [Shouldly](https://github.com/shouldly/shouldly/blob/master/build/rakelib/version.rake) a popular assertion framework

    desc "Gets build number based on git tags and commit."
    task :get_build_number do
        version_info = JSON.parse(get_build_version)
        @@build_number = "#{version_info['NugetVersion']}"
        @@assembly_version = "#{version_info['Major']}.#{version_info['Minor']}.#{version_info['Patch']}"
        puts "Version number will be #{version_info['NugetVersion']}"
    end

    def get_build_version
        gitflowversion = File.expand_path "../lib/GitVersion/GitFlowVersion.exe"
        `#{gitflowversion}`
    end