## Client script:

`require(game.ReplicatedStorage.Modules:WaitForChild("TweenServicePlus"))`

## Server script:

`local ts = require(game.ReplicatedStorage.Modules:WaitForChild("TweenServicePlus"))`

`wait(15)`

`local tween = ts:Construct(`
	`workspace.Part, `
	`TweenInfo.new(10, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), `
	`{`
		`Size = workspace.Part.Size * 3, `
		`Position = workspace.Part.Position + Vector3.new(0, 10, 0)`
	`}, `
	`.4, `
	`true)`

`tween:Play()`

`wait(5)`

`tween:Pause()`

`wait(5)`

`tween:Play()`