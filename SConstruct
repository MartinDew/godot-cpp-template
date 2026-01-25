#!/usr/bin/env python
import os
import sys

from methods import print_error

from SCons.Script import *

engine_path = ""
# fetch if there is a file called "engine_path" in the current directory
if os.path.isfile("engine_path.txt"):
	with open("engine_path.txt", "r") as f:
		engine_path = f.read().strip()

libname = "EXTENSION_NAME"
projectdir = "project"

localEnv = Environment(tools=["default"], PLATFORM="")

# Build profiles can be used to decrease compile times.
# You can either specify "disabled_classes", OR
# explicitly specify "enabled_classes" which disables all other classes.
# Modify the example file as needed and uncomment the line below or
# manually specify the build_profile parameter when running SCons.

# localEnv["build_profile"] = "build_profile.json"

customs = ["custom.py"]
customs = [os.path.abspath(path) for path in customs]

opts = Variables(customs, ARGUMENTS)
# if current os is windows
if (os.name == "nt"):
	opts.Add(BoolVariable("vsproj", "Generate a Visual Studio solution", False))
	opts.Add(BoolVariable("include_scripts", "Include GDScript files to vs solution", True))
	opts.Add(BoolVariable("build_vsproj", "Build project if generating vsproj", False))

opts.Update(localEnv)

Help(opts.GenerateHelpText(localEnv))

env = localEnv.Clone()

if not (os.path.isdir("godot-cpp") and os.listdir("godot-cpp")):
	print_error("""godot-cpp is not available within this folder, as Git submodules haven't been initialized.
Run the following command to download godot-cpp:

	git submodule update --init --recursive""")
	sys.exit(1)

env = SConscript("godot-cpp/SConstruct", {"api_version": 4.3, "env": env, "customs": customs})
opts.Update(env)

intermediate_dir = "intermediate/{}".format(env["platform"])
env["OBJDIR"] = intermediate_dir
env.VariantDir(intermediate_dir, ".", duplicate=0)

if env.get("is_msvc", False):
    env.Replace(CXXFLAGS=["/std:c++20"])
    # if avx available use it
    # env.Append(CXXFLAGS=["/arch:AVX"])
else:
    env.Replace(CXXFLAGS=["-std=c++20"])
    # if avx available use it
    # env.Append(CXXFLAGS=["-mavx"])

source_dirs = ["src/", "src/world_instance3d/", "src/core/"]
env.Append(CPPPATH=source_dirs)
sources = []
for source_dir in source_dirs:
	sources += Glob(os.path.join(source_dir, "*.cpp"), strings=True)

if env["target"] in ["editor", "template_debug"]:
	try:
		doc_data = env.GodotCPPDocData("src/gen/doc_data.gen.cpp", source=Glob("doc_classes/*.xml"))
		sources.append(doc_data)
	except AttributeError:
		print("Not including class reference as we're targeting a pre-4.3 baseline.")

# .dev doesn't inhibit compatibility, so we don't need to key it.
# .universal just means "compatible with all relevant arches" so we don't need to key it.
suffix = env['suffix'].replace(".dev", "").replace(".universal", "")

lib_filename = "{}{}{}{}".format(env.subst('$SHLIBPREFIX'), libname, suffix, env.subst('$SHLIBSUFFIX'))
print("Library filename: {}".format(lib_filename))
library = env.SharedLibrary(
	"bin/{}/{}".format(env['platform'], lib_filename),
	source=sources,
)

copy = env.Install("{}/extension/{}/".format(projectdir, env["platform"]), library)

default_args = [library, copy]

#windows
if (os.name == "nt"):
	if (env["vsproj"]):
		env.Tool("msvs")

		# Find every .gd file in the projectfile directory and subdirectories
		scripts = []
		if env["include_scripts"]:
			# If include_scripts is True, include all GDScript files
			# skip plugins and modules directories
			for root, dirs, files in os.walk(projectdir):
#                 if "addons" in dirs:
#                     dirs.remove("addons")  # skip addons directory
				for file in files:
					if file.endswith(".gd"):
						scripts.append(os.path.join(root, file))

		miscs = scripts if env["include_scripts"] else []

		args = ARGUMENTS.copy()
		if "target" in args:
			args.pop("target")  # remove vsproj from arguments to avoid confusion
		args["build_vsproj"] = True # default to not building the vsproj

		includes = []
		vs_srcs = []
		for source_dir in source_dirs:
			vs_srcs += Glob(os.path.join(source_dir, "*.c*"), strings=True)
			includes += Glob(os.path.join(source_dir, "*.h*"), strings=True)

		# if build_profile is set, add it to the misc files
		if env.get("build_profile", None):
			build_profile = env.get("build_profile", "build_profile.json")
			if os.path.isfile(build_profile):
				miscs.append(build_profile)
			else:
				print_error("Build profile file '{}' not found.".format(build_profile))
		miscs += Glob("./.clang-format", strings=True)  # add .clang-format file if it exists

		print("Using arguments for VS project: {}".format(args))
		args_str = " ".join(["{}={}".format(k, v) for k, v in args.items()])
		vs = env.MSVSProject(
			target = libname + env['MSVSPROJECTSUFFIX'],
			srcs = vs_srcs,
			incs = includes,
			localincs = Glob("godot-cpp/include/**.h*", strings=True) + Glob("godot-cpp/include/core/**.inl", strings=True),
			variant = ["editor|x64", "template_debug|x64", "template_release|x64"],
			# cmdargs = ["target=editor", "target=template_debug debug_symbols=yes", "target=template_release"],
			cmdargs = ["target=editor " + args_str, "target=template_debug " + args_str, "target=template_release " + args_str],
			auto_build_solution=0,
			misc = miscs,
		)

		env.Alias("vsproj", vs)

		projects = [vs]

		if (engine_path != ""):
			# run scons in the engine path with the current args:

			# after running scons, add the godot.vsproj to the projects
			vsprojpath = os.path.join(engine_path, "godot.vcxproj")
			if os.path.isfile(vsprojpath):
				# projects = ["{libname}.vcxproj".format(libname=libname), vsprojpath]
				projects.append(vsprojpath)
			else:
				print_error("The engine path provided does not contain a godot.vcxproj file.")

		sol = env.MSVSSolution(target = libname + ".sln", #+ env['MSVSSOLUTIONSUFFIX'],
			projects = projects,
			variant = ["editor|x64", "template_debug|x64", "template_release|x64"],
		)

		if env["build_vsproj"]:
			# build the solution if requested
			default_args += [sol, vs]
		else:
			default_args.clear()
			default_args = [sol, vs]

Default(*default_args)
