# Value function is (almost) the same under the python and the Julia code

## Python

```python
lambdas_selected = np.array([[0.0, 0.5, 0.5],
                    [0.1, 0.5, 0.4],
                    [0.2, 0.5, 0.3],
                    [0.3, 0.5, 0.2],
                    [0.4, 0.5, 0.1],
                    [0.5, 0.4, 0.1],
                    [0.6, 0.3, 0.1],
                    [0.7, 0.2, 0.1],
                    [0.8, 0.1, 0.1],
                    [0.9, 0.1, 0.0],
                    [1.0, 0.0, 0.0]])


valuef_values = valueF(lambdas_selected[:, 0:2])

fig, ax = plt.subplots(1, 1)
ax.plot(np.linspace(0, 1, num=11), valuef_values)
```

And the plot goes downwards from 17 to a bit below 15. 

[[images/python_vfi.png]]

[See here for the code details](https://github.com/cdagnino/LearningModels/blob/67c5fe3a054f94875a8b05790a135bf0090da3af/Notebooks/analyzing_VFI_results.ipynb)

### Julia

```Julia
lambdas_selected = [[0.0, 0.5, 0.5],
                    [0.1, 0.5, 0.4],
                    [0.2, 0.5, 0.3],
                    [0.3, 0.5, 0.2],
                    [0.4, 0.5, 0.1],
                    [0.5, 0.4, 0.1],
                    [0.6, 0.3, 0.1],
                    [0.7, 0.2, 0.1],
                    [0.8, 0.1, 0.1],
                    [0.9, 0.1, 0.0],
                    [1.0, 0.0, 0.0]]

valuef_values = V.(lambdas_selected)
plot(0:0.1:1, valuef_values, size=(1200, 1000))
```

And, again, the plot goes from 17 to around 15.

[[images/julia_vf.png]]

[See here for the code details](https://github.com/cdagnino/LearningModels/blob/67c5fe3a054f94875a8b05790a135bf0090da3af/Notebooks/aguirregabiria_julia.ipynb)
